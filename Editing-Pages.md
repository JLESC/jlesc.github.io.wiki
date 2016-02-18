## News Post

Copy the [`news post template`][news_post_template] into the [`_posts`][news_dir] folder, rename it to be a `.md` file while complying with the [naming convention][naming_convention] and fill in its content appropriately.

Within the content of the news post, you can use one separator `<!--more-->` to indicate the end of the teaser.
Usually, the teaser is the first paragraph and should end with this separator.
On the [news index][news_index] page only the teaser will be shown and the whole news post if no separator has been used.

[news_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_posts
[news_post_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/news_post
[news_index]: http://jlesc.github.io/news/index.html


<hr />

## Software Page

Software pages, those which show up in `jlesc.github.io/software/`, reside in the [`_software`][software_dir] folder.
To add a new software, copy the [`software template`][software_template] into this folder, rename it to be a `.md` file and fill it with your content accordingly.
It will automatically/-magically show up on the [software index page][software_index].

The `developers` YAML field is a list of developers, which will show up in the sidebar.
Each developer has a `name`, `email` and optional boolean flag to indicate, whether he or she is a lead developer of that software.

[software_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_software
[software_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/software_page
[software_index]: http://jlesc.github.io/software/index.html


<hr />

## Event Page

The events are split up into two groups: **upcoming** and **past**.

### Creating a New Event (_past_ or _upcoming_)

To add a new event (_upcoming_ or _past_), copy the appropriate template ([`event past template`][event_past_template] or [`event past template`][event_past_template]) into the corresponding folder ([`_events_past`][event_past_dir] or [`_events_upcoming`][event_upcoming_dir]), rename it to be a `.md` file while complying with the [[naming convention|Structure-and-Orientation#convention]] and fill it with your content accordingly.
It will automatically/-magically show up on the [events index page][event_index].

### Moving an Event from `upcoming` to `past`

Just move the `.md` file from [`_events_upcoming`][event_upcoming_dir] to [`_events_past`][event_past_dir] and change the `subnavbar` YAML field in it from `Upcoming` to `Past`.  
That's it.

[event_past_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/event_past_page
[event_upcoming_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/event_upcoming_page
[event_past_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_past
[event_upcoming_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_upcoming
[event_index]: http://jlesc.github.io/events/index.html


<hr />

## Project Page

Project pages, those which show up in `jlesc.github.io/projects/`, reside in the [`_projects`][project_dir] folder.
To add a new project, copy the [`project template`][project_template] into this folder, rename to be a `.md` file and fill it with your content accordingly.
It will automatically/-magically show up on the [projects index page][project_index].

[project_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_projects
[project_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/project_page
[project_index]: http://jlesc.github.io/projects/index.html


[naming_convention]: https://github.com/JLESC/jlesc.github.io/wiki#events-past-and-upcoming-and-news