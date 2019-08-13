This page will cover the basics on setting up this website to run locally for development purposes. If you have your own preferred setup for local WordPress development, go ahead and use that. This guide is for everyone else.

## Software to Install

macOS: Install [MAMP](https://www.mamp.info/en/) \
Windows: Install [WAMP](http://www.wampserver.com/en/)

These tools will install and set up and environment with Apache, MySQL, and PHP for you.

## Installation of Website

Clone this repository to a directory of your choice. I'd recommend that it goes into some sort of folder dedicated to websites because of how MAMP and WAMP work.

Start up the database and web server through MAMP's/WAMP's user interface. Once they are running, set the website directory in to the directory that you cloned this repository into.

Navigate to `http://localhost:8080` in a browser of your choice and create a new MySQL database called `wordpress`.

Navigate to the actual WordPress installation in your browser and walk through the WordPress setup process. It doesn't really matter how you fill the fields (be aware that the email that you submit may get emails from this local installation); however, note that the default login credentials for the blank database that you created are `root` for both the username and password (at least on MAMP).

If you want to have your local installation have the same content as the production (main deployed website), look at the [[migration guide|Migration]]. Be aware that you may not have full access the MySQL server set up by MAMP/WAMP, so make full use of the database search and replace functionality of the migration WordPress plugin (detailed in the [[migration guide|Migration]]).

## Startup

The primary theme of this installation is based on [Tonik](https://labs.tonik.pl/theme/), so installation of dependencies is required. Composer and NPM will need to be installed beforehand.

```
cd wp-content/themes/bpr2018
composer install
npm install
npm run dev
```

To have assets automatically compile on save, run:
```
npm run dev && npm run watch
```
