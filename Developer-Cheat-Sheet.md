This wiki page includes instructions on how to do the most commonly done things during web development.

For context, some of these sections may request you to run commands from one of these two directories:
- **repository root directory**: this is the "top level" directory of the website; includes the file `docker-compose.yml`
- **theme root directory**: this is the directory named `bpr2018` that contains of the files for the website's custom theme; this is located in `<repository_root_directory>/wp-content/themes` directory

## Starting Up the Website

First make sure that the Docker App or Docker Daemon is running. Then run the following command in the repository root directory:
```bash
make up
```

If you are running things on a Windows computer, run the following command instead:
```bash
docker-compose up -d
```

## Shutting Down the Website

These commands are safe to run even if the website is no longer running -- just be careful of shutting the website down while it's in the middle of doing something.

Run the following command in the repository root directory:
```bash
make down
```

If you are running things on a Windows computer, run the following command instead:
```bash
docker-compose down
```

## Changing the CSS of the Website

All of the CSS is actually saved in files with the file extension `.scss` which need to compiled to regular CSS for changes to appear on the website.

All `.scss` files are located in `<repository_root_directory>/wp-content/themes/bpr2018/resources/assets/sass`.

You can find and edit the appropriate CSS rule in this directory.

To compile your changes, run this command in the theme root directory:
```bash
npm run dev
```

You can then reload your the local website in your browser to see the changes.

To set things up so that new changes in the `.scss` files are automatically compiled as you save them run this command in the theme root directory:
```bash
npm run watch
```

Or you could equivalently run this command in the repository root directory:
```bash
make dev
```

This makes a script run continuously until you stop it manually. You can terminate the script by use the `ctrl - c` keyboard shortcut, or you can use the 'nuclear option' and close the terminal tab/window that the script is running in.

## Changing the HTML of the Website

When you need to make edits or additions to the HTML structure of the website, you'll probably need to edit files with the extension `.tpl.php`. These `.tpl.php` files are located in `<repository_root_directory>/wp-content/themes/bpr2018/resources/templates`.

Note that these are [PHP](https://www.php.net/docs.php) files and often call upon [WordPress APIs/functions](https://codex.wordpress.org). When you come across a PHP function that you are not familiar with, you can often find helpful posts on the internet by googling "wordpress <name_of_function>". This amazing community support is the beauty of using WordPress as the CMS (content management system) of the BPR website!

Note that you will not need to compile changes made to PHP files for your changes to take effect. You just might need to refresh your browser window.

### Debugging PHP

To print out the value of a PHP variable onto the webpage, you can call the `var_dump` function like so:
```php
var_dump($some_variable_name)
```

To have WordPress show error messages on webpages (they are silenced by default), add the following line to the bottom of `<repository_root_directory>/wp-config.php`. You may have create a new file called `wp-config.php` if it does not already exist.
```php
define( 'WP_DEBUG', true );
```

## Adding Script or Style Imports to the Head of the Website

If you want to import some kind of script like jQuery or D3.js into the website, you can do so in `<repository_root_directory>/wp-content/themes/bpr2018/functions.php`. There is function called `register_scripts` where scripts are imported.

In general, if you want to add a new script to `functions.php`, you should download the 'minified' script (usually with the file extension `.min.js`) and save it into the repository with the other scripts. This ensures that the website will self-host these dependencies, which may help maintainability and speed of the website in the long term.

## Using `git` to Commit and Push Changes

Here's a sample workflow:

```bash
git add -A                         # tells git that you want to include the changes to all files in the next commit
git status                         # checking commit status
git stash                          # puts away the new changes onto a stash
git pull                           # takes changes from git to my versions of the files
git checkout -b "new_branch_name"  # makes a new branch with the name after -b
git branch                         # shows all branches; press the 'q' key to exit
git stash apply                    # takes the most recent thing stashed and apply it
git add -A
git status
git commit -m "descriptive commit comment"
git push origin "new_branch_name"
git checkout master                # return to master branch
git branch -D "new_branch_name"
```

