### Contents

 1. [Install pip](#install-pip)
 2. [Install Ansible](#install-ansible)
 3. [Install DebOps](#install-debops)
 4. [Creating your project](#creating-your-project)

# Installation

In order to use "DebOps for WordPress", you'll need to install Ansible and [DebOps](http://debops.org) on your computer. You can only install these on MacOS X or Linux. *Windows isn't supported by default.*

To use "DebOps for WordPress" with Windows, you're going to need a virtual machine with Linux on it. You'll want to follow the installation steps on that machine instead of your Windows machine.

## Install pip

The easiest way to install Ansible and DebOps is with [pip](https://pip.pypa.io). If it isn't already installed, you can install it using one of the following command lines.

On MacOS X:

```bash
$ sudo easy_install pip
```

On Debian and Ubuntu:

```bash
$ sudo apt-get install python-pip
```

On Fedora:

```bash
$ sudo yum install python-pip
```

## Install Ansible

Due to an [Ansible bug](https://github.com/ansible/ansible/issues/10675), you will need to install a specific version of Ansible.

```bash
$ sudo pip uninstall ansible
$ sudo pip install -Iv https://pypi.python.org/packages/source/a/ansible/ansible-1.9.0.1.tar.gz
```

## Install DebOps

Installing DebOps is done through pip as well.

```bash
$ sudo pip install debops
```

### A note about MacOS X

For MacOS X users, you'll need to do another step due to another [Ansible bug](https://github.com/ansible/ansible/issues/8555). Replace `{username}` with your own username.

```bash
$ sudo ln -s ~/Library/Application\ Support/debops /usr/local/share/debops
```

You'll also need to set the `data-home` variable to `/usr/local/share/debops` in your `.debops.cfg`. You can find your `.debops.cfg` at the root of your project.

```ini
# .debops.cfg

data-home: /usr/local/share/debops
```

## Creating your project

The last step is to create a local copy of "DebOps for WordPress". This is where you'll make all the configuration changes to customize your WordPress server.

```bash
$ git clone https://github.com/carlalexander/debops-wordpress.git
$ cd debops-wordpress/
```