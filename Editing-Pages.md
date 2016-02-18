## Editing Events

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


## Editing News

The template is in `_templates/news_post`.
All instructions can be found in that template.
Read them carefully to the very end.


## Editing Projects

Project pages, those which show up on the [projects index][project_index] page under all topics they belong to, reside in the [`_projects`][project_dir] folder.

There is a speciality with project pages, as they will be used by an automated script to generate the _LaTeX_ sources for the annual JLESC report.
The curious can read more about the [[LaTeX Report Generator]].

**Before adding a new project, read the source of the [`project_page` template][project_template] carefully.**

Adding a new project starts with two steps:

1. Copy the [`project_page` template][project_template] to the [`_project` folder][project_dir] and rename it according to the scheme describe in the template's "_Hwo To Use This Template_"-comment.

2. Copy the accompanying _BibTeX_ file for the project's external references to the [`_bibliography/externals` folder][bib_external_dir] and name it exactly as the project file. But with the file extension `.bib` instead of `.md`.

No follow the instructions in both the project file and the corresponding _BibTeX_ file closely.

**Follow them both to the very end of the files!**

[project_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_projects
[project_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/project_page
[project_index]: http://jlesc.github.io/projects/index.html
[bib_external_dir]: https://github.com/JLESC/jlesc.github.io/blob/source/_bibliography/external


## Editing Software

Software pages, those which show up in `jlesc.github.io/software/`, reside in the [`_software`][software_dir] folder.
To add a new software, copy the [`software template`][software_template] into this folder, rename it to be a `.md` file and fill it with your content accordingly.
It will automatically/-magically show up on the [software index page][software_index].

The `developers` YAML field is a list of developers, which will show up in the sidebar.
Each developer has a `name`, `email` and optional boolean flag to indicate, whether he or she is a lead developer of that software.

[software_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_software
[software_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/software_page
[software_index]: http://jlesc.github.io/software/index.html
