## Editing Events

The same steps apply as for adding new content.
**Make sure you have read and understood the [[Contributor's Workflow]].**
Especially, make sure, you have updated your local copy.

The following steps are to be done in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#add-content]], after you have switched onto a separate branch.

The events are split up into two groups: **upcoming** and **past**.

### Creating a New Event (_past_ or _upcoming_)

To add a new event (_upcoming_ or _past_), copy the appropriate template ([`event past template`][event_past_template] or [`event past template`][event_past_template]) into the corresponding folder ([`_events_past`][event_past_dir] or [`_events_upcoming`][event_upcoming_dir]), rename it to be a `.md` file while complying with the [[naming convention|Structure-and-Orientation#convention]] and fill it with your content accordingly.
It will auto~~matically~~magically show up on the [events index page][event_index].

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#commit-changes]].


### Moving an Event from `upcoming` to `past`

Just move the corresponding `.md` file from [`_events_upcoming`][event_upcoming_dir] to [`_events_past`][event_past_dir].  
That's it.

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#commit-changes]].


[event_past_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/event_past_page
[event_upcoming_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/event_upcoming_page
[event_past_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_past
[event_upcoming_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_upcoming
[event_index]: http://jlesc.github.io/events/index.html


## Editing News

The same steps apply as for adding new content.
**Make sure you have read and understood the [[Contributor's Workflow]].**
Especially, make sure, you have updated your local copy.

The following steps are to be done in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#add-content]], after you have switched onto a separate branch.

The most five recent news will show up on the [front page][front_page].
All news will show up on both the [news index page][news_index] and the [news archive][news_archive].

**Before adding a new news post, read the source of the [`news_post` template][news_template] carefully.**

To add a new news post, copy the [`news_post template`][news_template] into the [`_posts`][news_dir] folder, rename it to be a `.md` file while complying with the [[news post naming convention|Conventions#news]] and fill it with your content accordingly.
It will auto~~matically~~magically show up on the [site's front page][front_page].

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#commit-changes]].

[front_page]: https://jlesc.github.io
[news_index]: https://jlesc.github.io/news/
[news_archive]: https://jlesc.github.io/news/archive
[news_template]: https://github.com/JLESC/jlesc.github.io/tree/source/_templates/news_post
[news_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_posts


## Editing Projects

The same steps apply as for adding new content.
**Make sure you have read and understood the [[Contributor's Workflow]].**
Especially, make sure, you have updated your local copy.

The following steps are to be done in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#add-content]], after you have switched onto a separate branch.

Project pages, those which show up on the [projects index][project_index] page under all topics they belong to, reside in the [`_projects`][project_dir] folder.

There is a speciality with project pages, as they will be used by an automated script to generate the _LaTeX_ sources for the annual JLESC report.
The curious can read more about the [[LaTeX Report Generator]].

**Before adding a new project, read the source of the [`project_page` template][project_template] carefully.**

Adding a new project starts with two steps:

1. Copy the [`project_page` template][project_template] to the [`_project` folder][project_dir] and rename it according to the scheme describe in the template's "_How To Use This Template_"-comment.

2. Copy the accompanying _BibTeX_ file for the project's external references to the [`_bibliography/externals` folder][bib_external_dir] and name it exactly as the project file. But with the file extension `.bib` instead of `.md`.

Now follow the instructions in both the project file and the corresponding _BibTeX_ file closely.

**Follow them both to the very end of the files!**

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#commit-changes]].

[project_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_projects
[project_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/project_page
[project_index]: http://jlesc.github.io/projects/index.html
[bib_external_dir]: https://github.com/JLESC/jlesc.github.io/blob/source/_bibliography/external


## Editing Software

The same steps apply as for adding new content.
**Make sure you have read and understood the [[Contributor's Workflow]].**
Especially, make sure, you have updated your local copy.

The following steps are to be done in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#add-content]], after you have switched onto a separate branch.

Software pages, those which show up on the [software index page][software_index], reside in the [`_software`][software_dir] folder.

**Before adding a new software, read the source of the [`software_page` template][software_template] carefully.**

To add a new software, copy the [`software_page template`][software_template] into the `_software` folder, rename it to be a `.md` file and fill it with your content accordingly.
It will auto~~matically~~magically show up on the [software index page][software_index].

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#commit-changes]].

[software_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_software
[software_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/software_page
[software_index]: http://jlesc.github.io/software/index.html
