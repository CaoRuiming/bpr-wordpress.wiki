This page contains implementation details and information on technologies used to build this website.

## Back End

The back end is just your typical WordPress setup (LAMP; i.e. Linux, Apache, MySQL, PHP). The website should typically be running on he latest version of WordPress.

## Front End

### Theme

Our main theme (the only theme we should use) is called `bpr2018` is based off [Tonik Labs' Starter WordPress theme](https://labs.tonik.pl/theme/) and thus includes some nice things like SASS preprocessing built-in.

### CSS

The website uses SASS preprocessing (more specifically, sassy css) for css and includes Bootstrap. Keep in mind that this is **Bootstrap 3**, and it will not support the all of the latest capabilities of Boostrap 4 and beyond. A long term goal is to eventually upgrade everything to use Bootstrap 4.

There is certain functionality from Bootstrap 4 that has been replicated in our theme. Most notably, the display classes for Bootstrap 4 (though only `block` and `none`) have been reimplemented.

### JavaScript

Currently, `jQuery 3.4.1` is integrated into our theme. For carousels, we currently use a library/utility called [Slick](http://kenwheeler.github.io/slick/).

### Fonts

We use two custom fonts: one for headers, and one for body text.

The header font is [ITC Caslon 224](https://www.onlinewebfonts.com/download/e4e5f106fecb6a113223b22aad654dd2). \
The body font is [Work Sans](https://fonts.google.com/specimen/Work+Sans).

Both of these fonts have been downloaded from the CDNs linked above and included in the theme files to reduce number of foreign domains pinged by our website.