# Virtual Environment (VE) Diagram

![VE General Diagram](schemas/ve-general.png)

# x86 Platform

## Install VirtualBox and Vagrant

### MacOS

---

The latest test was on a fresh installation of MacOS Ventura.

**Install Homebrew**

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Ensure Homebrew installed

```bash
% brew --version
Homebrew 3.6.20
Homebrew/homebrew-core (git revision a3d6d076ea1; last commit 2023-02-04)
Homebrew/homebrew-cask (git revision b6d9487113; last commit 2023-02-04)
```

If you get the error `-bash: brew: command not found`, please add **brew** to your **zsh** profile

```bash
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> $HOME/.zshrc
```

Visit [Home Page](https://brew.sh) for more details.

**Install Required Software**

```bash
brew install git virtualbox vagrant
```

Ensure software installed

```bash
% git --version
git version 2.39.1

% VBoxManage -version
7.0.6r155176

% vagrant --version
Vagrant 2.3.4
```

Visit [Git](https://git-scm.com), [VirtualBox](https://www.virtualbox.org/wiki/Documentation), and [Vagrant](https://developer.hashicorp.com/vagrant/docs) home pages for more details.

### Windows

---

This installation was tested on Windows 11 Pro and Windows 10 Pro (fresh installation on a vmware esxi-8).

```powershell
PS C:\> Get-ComputerInfo | select OsName, OsVersion, OsHardwareAbstractionLayer

OsName                   OsVersion  OsHardwareAbstractionLayer
------                   ---------  --------------------------
Microsoft Windows 11 Pro 10.0.22621 10.0.22621.819
```

```powershell
PS C:\Users\serge> Get-ComputerInfo | select OsName, OsVersion, OsHardwareAbstractionLayer
OsName                   OsVersion  OsHardwareAbstractionLayer
------                   ---------  --------------------------
Microsoft Windows 10 Pro 10.0.19045 10.0.19041.2251

```

**Install Required Software**

We use `winget` for installing the required software on Windows hosts.

**winget** is an open-source Windows package manager designed by Microsoft for Windows 10 and Windows 11. The client installs and manages applications using a CLI, similar to the apt package manager in Linux.

To check whether `winget` is installed on your Windows machine open the Windows Start menu, type `powershell`, and press **Enter**. In the PowerShell, run `winget` to check if the app is installed:

To install `winget` open the Windows Start menu, type store, and press Enter to open the Microsoft Store app. In the search bar, type `winget` and press Enter. In the results, click the **App Installer** application. On the App Installer page, click Get to install the app. Wait for the installation to finish.

Install Git

```powershell
PS C:\> winget install --id Git.Git -e --source winget
```

Install VirtualBox

```powershell
PS C:\> winget install --id Oracle.VirtualBox -e --source winget
```

Add Virtualbox folder to system PATH environment variable

```powershell
PS C:\> $env:Path = $env:Path + ";C:\Program Files\Oracle\VirtualBox"
```

Install Vagrant

```powershell
PS C:\> winget install --id Hashicorp.Vagrant -e --source winget
```

Add Vagrant folder to system PATH environment variable

```powershell
PS C:\> $env:Path = $env:Path + ";C:\HashiCorp\Vagrant\bin"
```

Run Git Bash and ensure git, virtualbox, and vagrant were installed

```powershell
PS C:\> & 'C:\Program Files\Git\bin\sh.exe' --login
```

```shell
$ git --version
git version 2.39.1.windows.1

$ VBoxManage.exe -version
7.0.6r155176

$ vagrant.exe --version
Vagrant 2.3.4
```

<mark>
If you wish to use VirtualBox on Windows, you must ensure that Hyper-V is not enabled on Windows.
</mark>

You can find more details in the Vagrant [official documentation](https://developer.hashicorp.com/vagrant/docs/installation#windows-virtualbox-and-hyper-v)

You can turn off the feature with the following Powershell command for Windows 10.

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
```

For Windows 11, you can use an elevated Powershell.

```powershell
bcdedit /set hypervisorlaunchtype off
```

Visit [Git](https://git-scm.com), [VirtualBox](https://www.virtualbox.org/wiki/Documentation), and [Vagrant](https://developer.hashicorp.com/vagrant/docs) home pages for more details.

### Linux

---

This installation was tested on Ubuntu Desktop 22.10 (fresh installation on a vmware esxi-8).

```shell
$ cat /etc/os-release | awk '/NAME|VERSION/'
PRETTY_NAME="Ubuntu 22.10"
NAME="Ubuntu"
VERSION_ID="22.10"
VERSION="22.10 (Kinetic Kudu)"
VERSION_CODENAME=kinetic
UBUNTU_CODENAME=kinetic
```

Install Required Software

```shell
sudo apt-get install git virtualbox vagrant
```

Ensure software installed

```bash
$ git --version
git version 2.37.2

$ vboxmanage -version
6.1.38_Ubuntur153438

$ vagrant --version
Vagrant 2.2.19
```

Visit [Git](https://git-scm.com), [VirtualBox](https://www.virtualbox.org/wiki/Documentation), and [Vagrant](https://developer.hashicorp.com/vagrant/docs) home pages for more details.

# ARM64 Platform (Apple M1/M2)

## Install VmWare Fusion and Vagrant

This installation was tested on Apple M1/M2 platform with fresh installed MacOS Ventura.

**Install Homebrew**

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Ensure Homebrew installed

```bash
% brew --version
Homebrew 3.6.20
Homebrew/homebrew-core (git revision a3d6d076ea1; last commit 2023-02-04)
Homebrew/homebrew-cask (git revision b6d9487113; last commit 2023-02-04)
```

If you get the error `-bash: brew: command not found`, please add **brew** to your **zsh** profile

```bash
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> $HOME/.zshrc
```

Visit [Home Page](https://brew.sh) for more details.

Install Git

```bash
brew install git
```

Install VMware Fusion

```bash
brew install --cask vmware-fusion
```

Run VMware Fusion and choose `Get a Free License Key`, you will be redirected to the VMware offical site.

![Vmware License](img/vmware-license.png)

Login with your existing account or create a new one

![Vmware Account](img/vmware-account.png)

Once you register an account go to the license download and obtain your free license key

![Vmware License Download](img/vmware-license-download.png)

Install Vagrant

```bash
brew install vagrant
```

Install VMware utility

```bash
brew install vagrant-vmware-utility
```

# Install Required Vagrant Plugin

## VirtualBox

```bash
vagrant plugin install vagrant-vbguest
```

Ensure plugin installed

```bash
% vagrant plugin list
vagrant-vbguest (0.31.0, global)
```

## VMware Fusion

```bash
vagrant plugin install vagrant-vmware-desktop
```

Ensure plugin installed

```bash
> vagrant plugin list
vagrant-vmware-desktop (3.0.1, global)
```

# Prepare Virtual Environment (VE)

Create a work folder (e.g. `myve`)

```bash
cd $HOME
mkdir myve
```

Go to the work folder and clone the GitHub repository

```bash
cd myve
git clone https://github.com/svergun/vagrant.git
```

**List of Pre-installed Packages**

* epel-release
* git
* bind-utils
* iftop
* lsof
* mc
* mtr
* net-tools
* nmap-ncat
* tar
* tcpdump
* telnet
* traceroute
* tree
* vim
* wget
* zip

## Run a Single Node Linux VE

---

![Single Node Linux VE](schemas/ve-linux_sn.png)

**Default Configuration**

* Default Node Count: `1`
* Default Distributive: `Linux CentOS 9s`
* Node Name: `node1`
* Node FQDN: `node1.example.com`
* Node IPv4: `192.0.2.101`
* Default user: `vagrant`
* Default Auth Method: `SSH private key`
* vCPU: `1`
* vRAM: `1024`

Go to the work directory

```bash
cd $HOME/myve/vagrant/centos-single-node
```

Run a virtual machine

```bash
vagrant up
```

Ensure the virtual machine is running

```bash
% vagrant status
Current machine states:

node1                     running (virtualbox)
```

Connect to the virtual machine

```bash
% vagrant ssh
[vagrant@node1 ~]$
```

See [Vagrant base commands](Vagrant-Base-Commands.md) and [virtual environment extended capabilities](https://github.com/svergun/vagrant/wiki/VE-Extended-Capabilities) to work with your VE.

## Run a Multi Node Linux VE

---

### VirtualBox

![Multi Node Linux VE](schemas/ve-linux_mn.png)

**Default Configuration**

* Default Node Count: `3`
* Default Distributive: `Linux CentOS 9s`
* Node Name: `node[1..3]`
* Node FQDN: `node[1..3].example.com`
* Node IPv4: `192.0.2.10[1..3]`
* Default user: `vagrant`
* Default Auth Method: `SSH private key`
* vCPU: `1`
* vRAM: `1024`

Go to the work directory

```bash
cd $HOME/myve/vagrant/centos-multi-node
```

Run a virtual machine

```bash
vagrant up
```

Ensure the virtual machine is running

```bash
% vagrant status
Current machine states:

node1                     running (virtualbox)
node2                     running (virtualbox)
node3                     running (virtualbox)
```

Connect to the virtual machine

```bash
% vagrant ssh node1
[vagrant@node1 ~]$

% vagrant ssh node2
[vagrant@node2 ~]$

% vagrant ssh node3
[vagrant@node3 ~]$
```

### VMware Fusion

![Linux Multi Node VE ARM64](schemas/ve-linux_mn_arm.png)

**Default Configuration**

* Default Node Count: `3`
* Default Distributive: `Linux CentOS 9s`
* Node Name: `node[1..3]`
* Node FQDN: `node[1..3].example.com`
* Node IPv4: `Dynamic`
* Default user: `vagrant`
* Default Auth Method: `SSH private key`
* vCPU: `1`
* vRAM: `1024`

Go to the virtual environment folder and switch to `mac-m1` git branch

```bash
cd $HOME/myve
git checkout mac-m1
```

Go to the work directory

```bash
cd vagrant/vmware
```

Run a virtual machine

```bash
vagrant up
```

Ensure the virtual machine is running

```bash
% vagrant status
Current machine states:

node1                     running (vmware_fusion)
node2                     running (vmware_fusion)
node3                     running (vmware_fusion)
```

Run `./post-provision.sh` script to configure `hosts` on the launched virtual machines

```bash
./post-provision.sh
```

Connect to the virtual machine

```bash
% vagrant ssh node1
[vagrant@node1 ~]$

% vagrant ssh node2
[vagrant@node2 ~]$

% vagrant ssh node3
[vagrant@node3 ~]$
```

---

See [Vagrant base commands](Vagrant-Base-Commands.md) and [virtual environment extended capabilities](https://github.com/svergun/vagrant/wiki/VE-Extended-Capabilities) to work with your VE.

## Run an Ansible VE

---

![Ansible VE](schemas/ve-ansible.png)

**Default Configuration**

* Number of controle nodes: `1`
* Control node hostname: `control`
* Control node FQDN: `control.example.com`
* Control node IPv4: `192.0.2.100`
* Control node vCPU: `1`
* Control node vRAM: `2048`
* Number of managed nodes: `2`
* Managed node hostname: `node[1..2]`
* Managed node FQDN: `node[1..2].example.com`
* Managed node IPv4: `192.0.2.10[1..2]`
* Managed node vCPU: `1`
* Managed node vRAM: `1024`
* Default user: `vagrant`
* Default Auth Method: `SSH private key`
* Base Image: `CentOS 9s`

Go to the work directory

```bash
cd $HOME/myve/vagrant/ansible-workshop
```

Run a virtual machine

```bash
vagrant up
```

Ensure the virtual machine is running

```bash
% vagrant status
Current machine states:

node1                     running (virtualbox)
node2                     running (virtualbox)
control                   running (virtualbox)
```

Connect to the control node and check the connectivity with managed nodes

```bash
% vagrant ssh control
[vagrant@control ~]$ ping -c 3 node1
PING node1.example.com (192.0.2.101) 56(84) bytes of data.
64 bytes from node1.example.com (192.0.2.101): icmp_seq=1 ttl=64 time=0.532 ms
64 bytes from node1.example.com (192.0.2.101): icmp_seq=2 ttl=64 time=1.02 ms
64 bytes from node1.example.com (192.0.2.101): icmp_seq=3 ttl=64 time=1.22 ms

--- node1.example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1999ms
rtt min/avg/max/mdev = 0.532/0.924/1.222/0.289 ms

[vagrant@control ~]$ ping -c 3 node2
PING node2.example.com (192.0.2.102) 56(84) bytes of data.
64 bytes from node2.example.com (192.0.2.102): icmp_seq=1 ttl=64 time=1.22 ms
64 bytes from node2.example.com (192.0.2.102): icmp_seq=2 ttl=64 time=1.03 ms
64 bytes from node2.example.com (192.0.2.102): icmp_seq=3 ttl=64 time=1.27 ms

--- node2.example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1999ms
rtt min/avg/max/mdev = 1.028/1.170/1.266/0.102 ms
```

See [Vagrant base commands](Vagrant-Base-Commands.md) and [virtual environment extended capabilities](https://github.com/svergun/vagrant/wiki/VE-Extended-Capabilities) to work with your VE.