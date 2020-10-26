We use Let's Encrypt and certbot to manage our SSL certificates

Once every 90 days, we will need to renew our SSL certificates for the website so that we don't lose https. You can check the expiration date of the SSL certificate of a website by visiting the website in a browser, clicking the padlock icon next to the url in the address bar, and then viewing the certificate.

## Process

Note: if we need to renew the SSL certificates on staging, we will have to start up staging first. Instructions on how to do this should be on another wiki page.

1. `ssh` into `root@brownpoliticalreview.org`
2. run the command `certbot renew` and wait until done; if a certbot process is already running, wait a few minutes and then kill it if it's still running (it might just be trying to automatically renew the certificates in the background)

