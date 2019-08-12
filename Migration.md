# Migration

This page will cover how to migrate data from the production site to a staging site. This is not the best guide, but it has worked at least once. We will assume that you have already followed the directions from the [[Deployment page|Deployment]] of this wiki.

## Migrating the Database

All of our WordPress sites run off MySQL databases, so if you can/want to dump then import the old database, feel free.

If you are trying to grab the database from a Bluehost website without SSH access, you'll probably have more luck using the help of plugins such as [All-in-One WP Migration](https://wordpress.org/plugins/all-in-one-wp-migration/). If you use one of these plugins, make sure to export **only the database**. Exclude other things like plugins to minimize the risk of transferring malware from production to the new website. If you are using a plugin to import data, you may want to increase the upload limits imposed by PHP by adding this to the bottom of `.htaccess`:

```
php_value upload_max_filesize 512M
php_value post_max_size 512M
php_value memory_limit 512M
php_value max_execution_time 600
php_value max_input_time 600
```

Once you have the database imported, update the contents with the url/IP address of the new website so that all urls are correct.

```sql
UPDATE wp_options SET option_value = REPLACE(option_value, 'oldurl.org', 'newurl.org') WHERE option_name = 'home' OR option_name = 'siteurl';
UPDATE wp_posts SET post_content = REPLACE (post_content, 'oldurl.org', 'newurl.org');
UPDATE wp_posts SET post_excerpt = REPLACE (post_excerpt, 'oldurl.org', 'newurl.org');
UPDATE wp_postmeta SET meta_value = REPLACE (meta_value, 'oldurl.org','newurl.org');
UPDATE wp_comments SET comment_content = REPLACE (comment_content, 'oldurl.org', 'newurl.org');
UPDATE wp_comments SET comment_author_url = REPLACE (comment_author_url, 'oldurl.org','newurl.org');
UPDATE wp_posts SET guid = REPLACE (guid, 'oldurl.org', 'newurl.org') WHERE post_type = 'attachment';
```

Alternatively, you can use [this website](https://rudrastyh.com/tools/sql-queries-generator) to generate the sql queries.

If, for some reason, you are a poor soul who has to run these queries through DigitalOcean's web console (ugh) and you use a Mac, the following applescript may come in handy if you run into reverse caps-lock issues.

```applescript
tell application "System Events"
	set textToType to "SQL_QUERY_HERE"
	delay 5
	repeat with i from 1 to count characters of textToType
		keystroke (character i of textToType)
		delay 0.1
	end repeat
end tell
```

It essentially simulates typing, which was unfortunately necessary for me at one point x\_x.

## Migrating Media/Uploads

All files uploaded to a WordPress site are saved to `wp-content/uploads`. To migrate these to the new server, simply copy the old uploads folder and transfer the contents to the new uploads folder. I say simple, but this may take hours because the uploads fold may be tens of gigabytes in size.
