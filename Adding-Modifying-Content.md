## Markup Language

### Markdown

Every file ending with `.md` is called a _Markdown_ file.
For a good introduction to this easy to learn and readable markup language see:
[Mastering Markdown](https://guides.github.com/features/mastering-markdown/).
Please note, that the
[GitHub Flavoured Markdown extension](https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown)
is not supported.

### Liquid Tags

A couple of specific _Liquid_ templating tags and variables are available.
These provide handy ways of including blocks of syntax highlighted code, including images or
citing publications.
See the page on [[Markup Language]] for details.


## Publications

Adding a new publication is as easy as adding another entry to a _BibTeX_ file.

### Steps for adding a new Publication

The same steps apply as for adding new content.
**Make sure you have read and understood the [[Contributor's Workflow]].**
Especially, make sure, you have updated your local copy.

The following steps are to be done in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#starting-contributions]].

1. open the file `_bibliography/jlesc.bib` in any UTF-8 capable text editor of your choice.

2. read the comments at the top of the file carefully

3. find the section of the year of the new publication

4. insert the BibTeX entry of the new publication at the appropriate position.
   the entries within one year are sorted according to the last name of the first author

5. save the file (make sure it's encoded as UTF-8)

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#starting-contributions]].

## People

A list of people participating in the JLESC program is shown on [this page](http://jlesc.github.io/about/people).
To add yourself to this list is easy.
Follow the same instructions as for all content, **make sure you have read and understood the [[Contributor's Workflow]]** and in [[Step 2 of the Contributor's Workflow|Contributor's Workflow#starting-contributions]] do the following:

1. open the file `_data/people.yml` in your favourite plain text editor

2. read the comment at the top of that file carefully

3. add the required block of YAML as the comment instructs you

4. save the file (make sure it's encoded as UTF-8)

[[Continue with Step 3 of the Contributor's Workflow|Contributor's Workflow#starting-contributions]].