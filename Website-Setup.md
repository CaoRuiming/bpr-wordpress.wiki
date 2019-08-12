# Website Setup

This page will cover loose ends after [[setting up a new server|Deployment]] and [[migrating content|Migration]].

You may notice that the website says that its theme is missing when you navigate to the front page. Just login to WordPress and change the theme to `bpr2018` (it may have a large `Tonik` logo).

A large part of the custom theme's functionality relies on ACF (Advanced Custom Fields), which is a plugin included in this repo. You'll need to activate the plugin from the plugins screen, go the `Custom Fields` link in the left menu bar of WordPress, and sync up the field groups.

Set up the Front Page by create a new page (if one doesn't already exist for the front/home page), going to `Settings > Reading > Your homepage displays`, and setting the setting to the new page. Next, edit the front page post and change its template to use `Front Page`.