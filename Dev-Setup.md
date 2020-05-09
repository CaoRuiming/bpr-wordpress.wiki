This page will cover the basics on setting up this website to run locally for development purposes. If you have your own preferred setup for local WordPress development, go ahead and use that. This guide is for everyone else.

## Software to Install

- [Docker](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/install/)

These tools will set up an environment with Apache, MySQL, and PHP for you. Look at `docker-compose.yml` in the root project directory for more details on how this project works with Docker.

## Installation of Website

Clone this repository to a directory of your choice.

Next, in the root directory of this project run this to start up the website.

```bash
docker-compose up -d
```

To shut down the website, run the following:

```bash
docker-compose down
```

Navigate to `http://localhost:8080` in a browser of your choice and walk through the WordPress setup process. It doesn't really matter how you fill the fields (be aware that the email that you submit may get emails from this local installation). Note that the login credentials for the database are set/saved in `docker-compose.yml` (you generally won't have to worry about this part).

If you want your local installation to have the same content as the production (main deployed website), look at the [[migration guide|Migration]]. Be aware getting full access the MySQL server in the docker container may be tricky, so make use of the database search and replace functionality of the migration WordPress plugin (detailed in the [[migration guide|Migration]]).

If you want to 'enter' any of the website Docker containers (there's one for WordPress and one for MySQL), you can use the following command. You can get the container names from `docker ps`.

```bash
docker exec -it <container_name> bash
```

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

## Docker Plugin Issues

If you are asked for FTP login credentials when dealing with plugins, this link may be helpful: https://gist.github.com/dianjuar/1b2c43d38d76e68cf21971fc86eaac8e
