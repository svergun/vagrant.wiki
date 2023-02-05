
You can change the OS distributive using environment variables.

List of valid distributives:

  * Red Hat Entreprise Linux
  * CentOS Linux
  * Oracle Linux
  * Fedora

Example how to discover CentOS distribitives using Vagrant CLI

```bash
vagrant cloud search --provider virtualbox --limit 100 --short centos | grep "generic/centos.*"
```

To change provisioning distributive use `VAGRANT_NODE_DISTR`

```bash
export VAGRANT_NODE_DISTR="centos/7"
vagrant up
```

Reset `VAGRANT_NODE_DISTR` to the default value

```bash
unset VAGRANT_NODE_DISTR
`