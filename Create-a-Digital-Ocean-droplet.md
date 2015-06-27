### Contents

 1. [Creating an SSH key](#creating-an-ssh-key)
 2. [Creating your droplet](#creating-your-droplet)
 3. [Setting up your domain](#setting-up-your-domain)

# Create a Digital Ocean droplet

This is a step-by-step guide to help you create a Digital Ocean droplet. If you're wondering what a droplet is, don't worry. A droplet is just the term Digital Ocean uses instead of using server. Both terms mean the same thing.

## Creating an SSH key

Before you begin, make sure that you've created an [SSH key in Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-keys-with-digitalocean-droplets). You only need to do this once.

## Creating your droplet

You want to click on `Create droplet` in the Digital Ocean control panel

![Top of the page](https://cldup.com/XgYCnEdxDi-3000x3000.png)

Replace `debops-wordpress` with the name that you want for your server. DebOps will use that name to store all server specific passwords in the `secret` directory.

![Middle of the page](https://cldup.com/sxP782VXgk-3000x3000.png)

Select a region that fits best for you. You don't need to select anything under `Available Settings`.

![Bottom of the page](https://cldup.com/TbpF9QZJx--3000x3000.png)

The last step is to select your Linux. The default Ubuntu version (14.04 x64) is the best option here. Make sure to also select an SSH key for the server.

Press `Create Droplet` and wait for your server to come online.

## Setting up your domain

Once your server is online, you'll want to point its IP address to a domain. You can do this yourself, but Digital Ocean can also do it for you. It's up to you.

If you want Digital Ocean to take care of it, you can follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean) to help you out. If it's your first time managing a domain with them, you might need to take a look at [this guide](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars) first. It'll walk you through the process of connecting Digital Ocean with your domain registrar (e.g. Namecheap).