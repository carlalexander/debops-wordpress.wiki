### Contents

 1. [Viewing your WordPress site](#viewing-your-wordpress-site)
 2. [Login into the WordPress site](#login-into-the-wordpress-site)
 3. [Connecting to the WordPress database](#connecting-to-the-wordpress-database)

# Using your WordPress site

So you've seen some magic and now have a [configured your server](https://github.com/carlalexander/debops-wordpress/wiki/Configuring-your-serve). It's time for you to use your shiny new WordPress site. We'll go over the different tasks you might want to do.

## Viewing your WordPress site

You can visit your WordPress site at `wordpress.example.com`. You should replace the address with the one you used in your `hosts` file. You should see the default WordPress homepage. 

## Login into your WordPress site

Next up, you'll want to login into your WordPress site to make changes. Just proceed to the login page by clicking "Log in" on the sidebar. You can also visit the login page by adding `/wp-login.php` to your site URL. 

You WordPress credentials are:

```
username: admin (default)  
password: generated (read below)
```

The default username is going to be `admin`. DebOps generates a unique password for you. You'll find it under `secret/wordpress/wordpress.example.com/credentials/admin/password`. You'll have to replace `wordpress.example.com` with the name of the server you chose earlier. 

## Connecting to the WordPress database

You might also want to connect to your WordPress database. By default, your database isn't accessible outside the server. You can still connect to it using an SSH tunnel. Here's an example of the credentials to use in [Sequel Pro](http://www.sequelpro.com/). It's the same in any other MySQL application.

![Sequel Pro Connect](https://cldup.com/DFIVhRvtDr-3000x3000.png)

You'll want to connect to the server using `root` like you've been doing all along. You might need to use the username in the address for it to work. In this case, it's `root@wordpress.example.com`.

To login to the database, you want the use the following information:

```console
host: 127.0.0.1
port: 3306
username: wordpress (default)
password: generated (read below)
```

The default username is going to be `wordpress`. DebOps generates a unique password for you. You'll find it under `secret/mariadb/wordpress.example.com/credentials/wordpress/password`. You'll have to replace `wordpress.example.com` with the name of the server you chose earlier. 