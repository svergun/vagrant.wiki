# Base Vagrant Commands

* Clone the Git repository
* Go to a Vagrantfile folder

  ```bash
  cd vagrant/centos-single-node
  ```

* Build the virtual machine

  ```bash
  vagrant up
  ```

* Check virtual machine status

  ```bash
  vagrant status
  ```

* Stop virtual machine

  ```bash
  vagrant halt
  ```

* Destroy virtual machines

  ```bash
  vagrant destroy
  ```

* Connect to a virtual machine

  ```bash
  vagrant ssh <node_name>
  ```

* Update VM image

  ```bash
  vagrant box list
  vagrant box prune
  vagrant box remove <box>
  ```

To find more options use `vagrant help`
