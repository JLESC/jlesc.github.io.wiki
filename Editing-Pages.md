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


- [[Editing Events]]
- [[Editing Projects]]
- [[Editing Software]]



[project_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_projects
[project_template]: https://github.com/JLESC/jlesc.github.io/blob/source/_templates/project_page
[project_index]: http://jlesc.github.io/projects/index.html
[bib_external_dir]: https://github.com/JLESC/jlesc.github.io/blob/source/_bibliography/external
