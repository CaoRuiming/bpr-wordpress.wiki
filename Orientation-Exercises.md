Here are some tasks/exercises for new developers to get familiar with doing development work on the website.

You can access the [[Developer Cheat Sheet]] for instructions on how to make common edits to the website.

## Task 1

Edit the styling of the website so that the body text colors of the front page of the website are a vivid color of your choice (just do something noticeable).

## Task 2

Duplicate the carousel at the top of the homepage so that there are two carousels, one on top of the other. The end result should look like [this screenshot](https://drive.google.com/file/d/1KpmaEPRsTH0JY_cZ7_me6OJ3FmQPw9a-/view?usp=sharing)

This task maybe tricky, so here are some tips:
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
- the following documentation links may be helpful
    - https://developer.wordpress.org/reference/functions/get_the_date/
    - https://www.php.net/manual/en/datetime.format.php


 