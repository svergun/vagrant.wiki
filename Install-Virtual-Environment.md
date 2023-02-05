# VE General Diagram

![VE General Diagram](schemas/ve-general.png)

# x86 Platform

## VirtualBox

### MacOS

The latest test was on a fresh installation of MacOS Ventura.

#### Install Homebrew

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Ensure Homebrew installed

```bash
% brew --version
Homebrew 3.6.20
Homebrew/homebrew-core (git revision a3d6d076ea1; last commit 2023-02-04)
Homebrew/homebrew-cask (git revision b6d9487113; last commit 2023-02-04)
```

Visit [Home Page](https://brew.sh) for more details.

#### Install Required Software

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

#### Install Required Vagrant Plugin

```bash
vagrant plugin install vagrant-vbguest
```

Ensure plugin installed

```bash
% vagrant plugin list
vagrant-vbguest (0.31.0, global)
```
