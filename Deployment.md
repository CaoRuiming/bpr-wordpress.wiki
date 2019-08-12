# Deployment

This document will contain instructions and general notes on deploying this website (applicable to both staging and production).

## Current Setup

The current staging site is hosted by [DigitalOcean](https://www.digitalocean.com/). DNS is managed by [Bluehost](https://www.bluehost.com/), and the domain name is registered through [GoDaddy](https://www.godaddy.com/).

## Setting Up the Server

1. Create a new [WordPress Droplet](https://marketplace.digitalocean.com/apps/wordpress) on Digital Ocean (running Ubuntu v18.0.4). You may add your public SSH key to the server, but password authentication may be more reliable.
2. SSH into the droplet (root@\<IP address\>).
3. Go through installation process. **Put in IP address when asked for the domain.** If you don't, the website will appear very broken.
4. Install composer using [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04). Composer is a PHP package manager and will be required to install dependencies. Alternatively, use the code block in the following section.
5. Install npm using something like `sudo apt-get install nodejs npm`. This is a JavaScript package manager and will also be required to install dependencies.
6. Clone this repo to `/var/www` and navigate to theme root directory (`bpr-wordpress/wp-content/themes/bpr2018`).
7. Run `composer install && npm install` to install all dependencies. You may run these commands separately (order doesn't matter). This may take a while.
8. Build the front end assets using the command `npm run prod`.
9. Create the file `.htaccess` to repo root directory using command `touch .htaccess`.
10. Set correct permissions using [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-18-04) (only the permissions section, not the whole thing). Tl;dr look at the section below covering permissions.
11. Within `/var/www/`, copy `wp-config.php` from `html` to the repo (`bpr-wordpress`).
12. Rename `html` to something else, and rename `bpr-wordpress` to `html`.
13. Go to IP address in browser (http://\<IP address\>) and set up WordPress.
14. [[Data migration is covered in a separate page|Migration]].

### Installing Composer

```bash
sudo apt update
sudo apt install curl php-cli php-mbstring git unzip
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

### Setting Up Server File Permissions

```bash
sudo chown -R www-data:www-data /var/www/bpr-wordpress
sudo find /var/www/wordpress/ -type d -exec chmod 750 {} \;
sudo find /var/www/wordpress/ -type f -exec chmod 640 {} \;
```