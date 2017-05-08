# NEW: Edit your page online 

If you want to update an already existing page, you **do not** need to follow the standard Github procedure. Instead, simply [browse the code](https://github.com/JLESC/jlesc.github.io) online to find the file you want to edit and click on `Edit this file` (pencil in the upper right corner of the file viewer). Please select `Create a new branch for this commit and start a pull request.` when you are done and **do not** try to push to `source` directly. 

Find out more here: https://help.github.com/articles/editing-files-in-your-repository. Dead simple, no more pull, branch, edit, add, commit, etc. Note that your changes will still be reviewed by a moderator, though.

This applies only if the file (e.g. the [project](https://github.com/JLESC/jlesc.github.io/tree/source/_projects) or the people's [database](https://github.com/JLESC/jlesc.github.io/blob/source/_data/people.yml)) already exists. Otherwise, proceed with the guides provided here/below. 

## What?
The [JLESC website](https://jlesc.github.io) is a set of static HTML5 pages generated with a tool written in [Ruby](https://www.ruby-lang.org/en/) called [Jekyll](https://jekyllrb.com).

## How?
To add or modify the content of specific parts of the website, only a few plain text files written with the [Markdown](https://en.wikipedia.org/wiki/Markdown) markup language have to be edited.

There is one general rule for getting into editing:

> [Read the source, Luke!](http://blog.codinghorror.com/learn-to-read-the-source-luke/)

### Really?
Don't get afraid of the overwhelming number of additional documentation pages to the right.
It all comes down to this: create a pull request and wait for a maintainer to approve. If you do not know how to do that, here are the three basic steps to follow:

1. Fork and clone the repository  
   first read [[Basic Setup]] and continue with [[Contributor's Workflow|Contributor's Workflow#preparations]] for details

2. Add new or correct and extend existing content  
   after reading [[Structure and Orientation]], see [[Basic Editing Knowledge]], [[Editing Data]] and [[Editing Pages]] for details

3. Push your changes to your fork and open a pull request.  
   see [[Step 3 ff. in Contributor's Workflow|Contributor's Workflow#commit-changes]]

There is also a comprehensive guide from GitHub on [sending pull requests](https://help.github.com/articles/using-pull-requests).

## Ok?
Read the [[Rationale]] for details on the choice for Ruby/Jekyll and this procedure.