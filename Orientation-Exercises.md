Here are some tasks/exercises for new developers to get familiar with doing development work on the website.

You can access the [[Developer Cheat Sheet]] for instructions on how to make common edits to the website.

## Task 1

Edit the styling of the website so that the body text colors of the front page of the website are a vivid color of your choice (just do something noticeable).

## Task 2

Duplicate the carousel at the top of the homepage so that there are two carousels, one on top of the other. The end result should look like [this screenshot](https://drive.google.com/file/d/1KpmaEPRsTH0JY_cZ7_me6OJ3FmQPw9a-/view?usp=sharing).

This task may be tricky without prior knowledge of PHP and JavaScript, so here are some tips:
- The second carousel should not have the line `$categories = get_field('featured_post_categories_carousel');`
- You may need to comment out/remove one of the script tags like the one below:
```php
<script>
  $('.carousel').slick({
    infinite: true,
    autoplay: true,
    autoplaySpeed: 10000,
    arrows: true,
    prevArrow: $('.carousel-prev'),
    nextArrow: $('.carousel-next')
  });
</script>
```

## Task 3

If you check out the current format of the post dates on the home page, you'll see that they are formatted like `January 1, 20XX`. Change the formatting for all publish dates on the home page so that they are of the format `1 January 20XX`.

Hints:
- looks at the files with the file extension `.tpl.php` in the directory `<repository_root_directory>/wp-content/themes/bpr2018/resources/templates/partials/post`
- for the carousel, you may need to look in `front-page.tpl.php`
- the following documentation links may be helpful
    - https://developer.wordpress.org/reference/functions/get_the_date/
    - https://www.php.net/manual/en/datetime.format.php

## Task 4

Add a new script in a new `.js` file to the website! This script should show an alert to users using the following JavaScript:
```js
alert('the script is working!);
```

If you want, you can make the script to fancier things as well.

To import the new script, you'll to update `<repository_root_directory>/wp-content/themes/bpr2018/functions.php`. Look at how `alert.js` is integrated into the website as an example of how to do the same for your script.
 