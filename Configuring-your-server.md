### Contents

 1. [Add your server to the hosts file](#add-your-server-to-the-hosts-file)
 2. [Run the common DebOps playbook](#run-the-common-debops-playbook)
 3. [Run the WordPress DebOps playbook](#run-the-wordpress-playbook)
 4. [Connecting to your configured server](#connecting-to-your-configured-server)

# Configuring your server

Now that you [created a server](https://github.com/carlalexander/debops-wordpress/wiki/Creating-a-server), it's time to configure everything. This only requires typing two commands, but each takes between 5 and 10 minutes.

*This page assumes that you've already completed all the [installation steps](https://github.com/carlalexander/debops-wordpress/wiki/Installation). If you haven't or aren't sure, take a moment to go over them.*

## Add your server to the hosts file

Before you can begin, you'll need to add the address of your new server to the `hosts` file. It's found in `inventory` directory of your project. The address needs to be added under both the `[all_servers]` and `[wordpress]`. 

If you haven't configured a domain, you should replace `wordpress.example.com` with the IP address of your server.

```ini
# inventory/hosts

[all_servers]
wordpress.example.com

[wordpress]
wordpress.example.com
```

## Run the common DebOps playbook

Your first step is to install and configure all essential services of your server. This creates the foundation needed to install and configure WordPress. You just need to type this command to get started.

```bash
debops -u root
```

You'll get the following warning almost right away.

```bash
PLAY [Gather default and custom facts] ****************************************

GATHERING FACTS ***************************************************************
The authenticity of host '123.456.78.90 (123.456.78.90)' can't be established.
RSA key fingerprint is 11:eb:57:f3:a5:c3:e0:77:47:c4:15:3a:3c:df:6c:d2.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and Enter to continue. This step can take 5-10 minutes. So go grab a coffee or take stretch while the magic happen.

## Run the WordPress playbook

Now, you still don't have a configured WordPress site. You still need to install and configure WordPress. This is done using this command.

```bash
debops wordpress -u root
```
You don't need to wait for a prompt this time. You can just sit and relax. This step can take 5-10 minutes as well.

## Connecting to your configured server

Once the second script is done, you'll have a server that's configured and functional. You can visit your WordPress site at `wordpress.example.com` (replace this with the address you used).

You can also connect to it using SSH. By default, you have to specify the root account.

```bash
ssh wordpress.example.com -l root
```