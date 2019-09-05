This document will contain instructions and general notes on deploying this website (applicable to both staging and production).

If you wish to deploy updates to existing servers, look at the section at the bottom of the page.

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

If you haven't renamed the repo root folder to `html`:
```bash
sudo chown -R www-data:www-data /var/www/bpr-wordpress
sudo find /var/www/bpr-wordpress/ -type d -exec chmod 750 {} \;
sudo find /var/www/bpr-wordpress/ -type f -exec chmod 640 {} \;
```

Else:
```bash
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html/ -type d -exec chmod 750 {} \;
sudo find /var/www/html/ -type f -exec chmod 640 {} \;
```

## Deploying Updates

If you want to push updates to an existing instance of this website, you're looking in the right place! Follow these steps:

1. Make sure your updates are committed and push to Github.
2. SSH into the server (`ssh root@\<IP address or url\>`).
3. Navigate to the root directory of the WordPress installation (`/var/www/html`) and stash all uncommitted changes using `git stash` (run `git add -A` before stashing if there are untracked changes).
4. `git pull`
5. `git stash pop`
6. Navigate to the theme directory (`/var/www/html/wp-content/themes/bpr2018`) and run `npm run prod` to build the front end assets.
7. Logout.