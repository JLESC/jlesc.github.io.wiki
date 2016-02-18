Copy the [`news_post` template][news_post_template] into the [`_posts`][news_dir] folder, rename it to be a `.md` file while complying with the [[naming convention for news posts|Conventions#news]] and fill in its content appropriately.

Within the content of the news post, you can use one separator `<!--more-->` to indicate the end of the teaser.
Usually, the teaser is the first paragraph and should end with this separator.
On the [news index][news_index] page only the teaser will be shown and the whole news post if no separator has been used.


## Special YAML Front Matter Fields

- **`title`**  
  The title of the news post.
  Try to keep it short but descriptive.

- **`date`**  
  The date the news post was written and published.
  Stick to the [[date format|YAML-Front-Matter#yaml-datetime]].

- **`updated`**  
  In case the news post has received a significant update, put in the date of the last update.
  Stick to the [[date format|YAML-Front-Matter#yaml-datetime]].

- **`author`**  
  The person ID of the author of the news post as defined in the [[people database|Editing-Data#editing-people]].


[news_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_posts
[news_post_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/news_post
[news_index]: http://jlesc.github.io/news/index.html
