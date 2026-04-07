ansible-role-pve-qemu
=====================

> This role adapts the disk image and VM deployment from [ansible-role-local-vm](https://github.com/puetzp/ansible-role-local-vm) to Proxmox VE. The setup described in here is also quite opinionated and it is recommended to clone/fork it and adjust it to your needs if you are interested in trying it out.

This [Ansible](https://docs.ansible.com/) role uses [FAI](https://fai-project.org/fai-guide/) to build raw disk images and create QEMU virtual machines (VM) on the Proxmox Virtual Environment (Proxmox VE) platform. VMs created by this role feature a fresh Debian 13 (`trixie`) operating system, installed from scratch by FAI.

For each VM a new raw disk image is created in the following way:

- set up separate partitions for EFI and LVM and installs Debian 13
- create network configuration for a single interface and assign a static IPv4 address
- set hostname and FQDN using the static IPv4 address via `/etc/hosts`
- create a user `ansible` with a specific password defined by the dev
- add the dev's SSH public key to the `authorized_keys` of `ansible`
- add an initial nameserver entry to `/etc/resolv.conf`
- copy `/etc/fai/apt/sources.list` to the disk image at `/etc/apt/sources.list`

Then Ansible transfers the disk image to a Proxmox VE node and creates a new VM, imports the raw disk image and configures it as the first disk and boot device. After booting the VM is reachable via SSH and ready to be configured by other Ansible plays.

> Since the disk image is created as root on the deployment server and it is possible to modify files outside of the chroot during the `configure` phase (see also [FAI tasks](https://fai-project.org/fai-guide/#tasks)), the role also adds the SSH host keys from the disk image to the global SSH known hosts file (located at `/etc/ssh/ssh_known_hosts`) on the deployment server. Depending on how this file is then distributed, this avoids the TOFU ("trust on first use") problem and enables users to connect to new VMs via SSH without the usual warning from `ssh`.

This role runs Ansible tasks on two types of nodes:

- the deployment server (`localhost`) that initiates the play and creates the disk image locally
- one or more Proxmox VE nodes, to which the tasks of creating VMs and mounting the disk images are delegated

The following steps are necessary to enable the deployment server to build raw disk images and instruct Proxmox VE nodes to create the corresponding VMs.

Preparation
-----------

> The following instructions assume that this Ansible role and its dependencies are installed in a Debian-based operating system such as Debian 13 or Ubuntu 24.04.

Start by installing FAI. While the [FAI Guide](https://fai-project.org/fai-guide/#_install_the_fai_packages) and the [homepage](https://fai-project.org/download/) provide instructions on this, the necessary steps to use FAI with this role differ slightly from the recommended installation process, because fewer packages are needed to create disk images:

```sh
# as root

echo "deb https://fai-project.org/download trixie koeln" > /etc/apt/sources.list.d/fai.list
wget https://fai-project.org/download/fai-project.gpg -O /etc/apt/trusted.gpg.d/fai-project.gpg
```

```sh
sudo apt update
sudo apt install --no-install-recommends fai-server fai-setup-storage qemu-utils
```

Then prepare the FAI configuration space and install the Ansible role by cloning the repository:

```sh
cd $HOME
git clone git@github.com:puetzp/ansible-role-pve-qemu.git
```

The `fai-diskimage` command requires a basefile to build disk images having a specific operating system. Execute the following command once to create a basefile for Debian 13:

```sh
cd $HOME/ansible-role-local-vm/fai/basefiles
sudo ./mk-basefile TRIXIE64
```

The package source from which `mk-basefile` creates the basefile is hardcoded into the script. Adjust this line if you have access to a local or internal mirror for `trixie`:

```
MIRROR_DEBIAN=http://deb.debian.org/debian/
```

Also ensure that `/etc/fai/apt/sources.list` contains valid sources for Debian 13. These sources are used by FAI to install additional packages into the disk image and could also contain an internal or local mirror:

```
deb http://deb.debian.org/debian trixie main
deb http://deb.debian.org/debian-security trixie-security main
```

> Ensure that the SSH public key of the user that runs Ansible on the deployment server can be used to connect to the Proxmox VE nodes as user `root`.

VM Installation
---------------

Since the Ansible role starts to run on `localhost` (deployment server) no inventory file is required, only some host variables. The variables also mention the Proxmox VE nodes that need to run a subset of the tasks from the play. The following configuration assumes that your playbooks are located in `$HOME/ansible`.

```yml
# $HOME/ansible/host_vars/localhost.yml
---
ansible_connection: local

# Common domain used to configure the fully-qualified domain names of all VMs.
domain: internal

# Encrypted password for user 'ansible'. For example this is the hash of
# the string `foobar`, generated via `openssl passwd -6`.
password: $6$E9akWI2zpi.biv1g$YHGfQ2dzfmFsAbEpX/j7t22K5qqJTevm3XfslT4GiI9GYdsE8lZeFWpgal8D66sLr.r2Y/tppnhFNxFTc4o7V.

# Your SSH public key.
ssh_key: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"

# Initial DNS server for early bootstrapping.
dns: 192.168.3.100

# VMs to be installed. Existing VMs are skipped.
virtual_machines:
  dns:
    vmid: 1000                # optional, defaults to the next free VM ID
    node: pve.internal        # some tasks are delegated to this node, so make sure its resolvable via DNS
    storage: local-lvm
    cpu: 2
    memory: 2048
    interface: ens18
    ip: 192.168.2.100
    gateway: 192.168.2.1
  ntp:
    node: pve.internal
    storage: local-lvm
    cpu: 2
    memory: 2048
    interface: ens18
    ip: 192.168.2.101
    gateway: 192.168.2.1
  netbox:
    node: pve.internal
    storage: local-lvm
    cpu: 4
    memory: 8192
    interface: ens18
    ip: 192.168.2.102
    netmask: 255.255.255.0    # optional, defaults to `255.255.255.0`
    gateway: 192.168.2.1
```

Use the following example playbook to create the VMs:

```yml
# $HOME/ansible/deploy-vms.yml
---
- hosts: localhost
  gather_facts: false
  roles:
    - role: ../ansible-role-pve-qemu
```

```sh
ansible-playbook -K deploy-vms.yml
```

> Note that a sudo password needs to be passed to Ansible via the `-K` parameter, because FAI needs to execute the `fai-diskimage` command as root to build the disk image on the local system.

In this example the result of the play are three VMs accessible via SSH:

- `dns.internal`
- `ntp.internal`
- `netbox.internal`

No TOFU warning should appear when connecting to a new VM:

```sh
ssh ansible@192.168.2.101
```

Benefits of locally-built disk images
-------------------------------------

As mentioned in the introduction the pattern of building a host-specific disk image from scratch on a deployment server provides some neat benefits regarding key distribution:

Since the deployment server runs scripts inside the chroot that is later converted to a disk image, it is possible to extract SSH host keys and add them to the global `known_hosts` file at `/etc/ssh/ssh_known_hosts`. When other Ansible plays that configure the new VMs are executed from the same server, the TOFU ("trust on first use") problem can be avoided and `ssh` does not need to ask the user to examine the SSH host key fingerprint.

Since the disk images are transferred over a secure channel to the Proxmox VE node that hosts the new VM, the SSH host key material does not need to be regenerated.

This approach could also be used to e.g. configure a WireGuard interface inside the disk image, extract the public key and configure the new host as a peer of the deployment server, before the disk image is transferred to Proxmox VE and started in a new VM. Thus the deployment server and the new VM are configured as WireGuard peers right from the first boot.
