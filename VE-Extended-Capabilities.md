
# Change OS Distributive

`CentOS 9s` is a default distributive for all virtual machines. You can change the OS distributive using `VAGRANT_NODE_DISTR` environment variable.

**List of valid distributives**

* Red Hat Entreprise Linux
* CentOS Linux
* Oracle Linux
* Fedora

This is an example how to discover CentOS, RHEL, OEL, and Fedora distribitives created by the [Roboxes project](https://roboxes.org) using Vagrant CLI

```bash
vagrant cloud search --provider virtualbox --limit 1000 --short generic | awk '/^generic\// && /centos|rhel|oracle|fedora/' | sort
```

Set `VAGRANT_NODE_DISTR` to change a provisioning distributive

```bash
export VAGRANT_NODE_DISTR="generic/centos8"
vagrant up
```

To reset `VAGRANT_NODE_DISTR` to the default value use `unset` command

```bash
unset VAGRANT_NODE_DISTR
```

# Change a Number of VMs

To change the number of provisioned virtual machines use `VAGRANT_NODE_COUNT` environment variable

```bash
export VAGRANT_NODE_COUNT=5
vagrant up
```

To reset `VAGRANT_NODE_COUNT` to the default value use `unset` command

```bash
unset VAGRANT_NODE_COUNT
```
