This page will cover how to add ssl/https to a running server. This will assume you have set up a server using the steps outlined in the [[Deployment page|Deployment]] of this wiki.

We will be using Let's Encrypt to get an ssl certificate for free! Fortunately for us, certbot is already installed to our [Wordpress DigitalOcean Droplet](https://marketplace.digitalocean.com/apps/wordpress).

Before we get into certbot stuff, you need to set up the appropriate DNS records (managed in Bluehost as of summer 2019) for `our-awesome-url.org` and `www.our-awesome-url.org`. You'll essentially want to point them both to the IP address of the server you set up. Chances are that you'll need to set up new `A` records.

Once your DNS is all set up, all you have to do is ssh into the server and run the following the command:

```bash
certbot --apache -d our-awesome-url.org -d www.our-awesome-url.org
```

Once that's set up, you'll need to make sure that WordPress will default to https. Go to `Settings > General > WordPress Address (URL)` and `Settings > General > Site Address (URL)` and set them both to use the new https url.

You may also want to set up Apache so that it automatically redirects http traffic to https. Add the following lines to `.htaccess`:

```
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R,L]
```

# Past Config Issue (for future reference)

We had an issue in the past where redirection from http to https would change `http://brownpoliticalreview.org` to `https://<IP address of server>`. This issue was due to incorrect configurations in Apache. To fix this issue, navigate to `/etc/apache2/sites-enabled` and, for each of the files in this directory, replace all instances of the IP address with the correct website URL (e.g. "brownpoliticalreview.org").