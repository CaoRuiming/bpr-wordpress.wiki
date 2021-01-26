This wiki page includes instructions on how to do the most commonly done things during web development.

For context, some of these section may request you to run commands from one of these two directories:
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

If ou are running things on a Windows computer, run the following command instead:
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
npm run dev && npm run watch
```


