### Contents

 1. [Install pip](#install-pip)
 2. [Install Ansible](#install-ansible)
 3. [Install DebOps](#install-debops)
 4. [Creating your project](#creating-your-project)

# Installation

A note about Ansible:
>Ansible manages servers in an "agentless" manner. That means that there's no need to install anything on your server before using it. It does everything from your computer. For more details about Ansible and DebOps, click [here](https://github.com/carlalexander/debops-wordpress/wiki#what-is-it-made-of).

This means there's nothing to install on your server. You don't need a server yet. Everything in this section takes place on your computer. 

So what do you need to use "DebOps for WordPress"? You'll need to install Ansible and DebOps on your computer. You can only install these on MacOS X or Linux. *Windows isn't supported by default.*

There's a workaround to use "DebOps for WordPress" with Windows. You're going to need a virtual machine with Linux on it. You'll want to follow the installation steps on that machine instead of your Windows machine.

## Install pip

The easiest way to install Ansible and DebOps is with [pip](https://pip.pypa.io). It's a tool used to install Python packages on your computer. You can install it using one of the commands below. If you're not sure if it's installed, you can install it again. Nothing will happen.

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

For MacOS X users, you'll need to do another step due to another [Ansible bug](https://github.com/ansible/ansible/issues/8555).

```bash
$ sudo ln -s ~/Library/Application\ Support/debops /usr/local/share/debops
```

You'll also need to set the `data-home` variable to `/usr/local/share/debops` in your `.debops.cfg`. You can find your `.debops.cfg` at the root of your project.

```ini
# .debops.cfg

[paths]
data-home: /usr/local/share/debops
```

## Creating your project

The last step is to create a local copy of "DebOps for WordPress". This is where you'll make all the configuration changes to customize your WordPress server.

```bash
$ git clone https://github.com/carlalexander/debops-wordpress.git
$ cd debops-wordpress/
```