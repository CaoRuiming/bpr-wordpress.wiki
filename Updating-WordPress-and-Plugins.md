At least once a month, we should update the website's version of WordPress and plugins to avoid security breaches.

## Process

1. Launch the website locally using Docker or your preferred WordPress environment
2. Log in to the admin console locally and [update WordPress](https://wordpress.org/support/article/updating-wordpress/#one-click-update)
3. Next, update the plugins on the plugin updates page, checking for breaking changes
4. Commit and push the local repository to master
5. `ssh` into `root@brownpoliticalreview.org`
6. (Optional) run `sudo apt update`, `sudo apt upgrade` (type yes when prompted)
7. Navigate to `/var/www/html`
8. Run `git add -A`, `git stash`, `git pull`, `git stash apply`
9. Open the website in a browser to make sure that nothing is broken
10. (Optional) Run `sudo reboot [now]` when there is low website traffic
11. Log out of the `ssh` session
12. (Optional, but recommended) create a new snapshot (backup) of the server through the [DigitalOcean](https://www.digitalocean.com) website