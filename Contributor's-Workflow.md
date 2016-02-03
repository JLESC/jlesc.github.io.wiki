This assumes, you have read and followed [[Basic Setup]].


## Update Your Local Copy

Before you start editing, you should, by all means, update your local copy to contain all changes
to the website added since you worked on your local copy the last time, i.e. pull the `source`
branch from `upstream`.

We assume, your are in the working directory of your local copy of the JLESC website (e.g. in
`$HOME/projects/jlesc.github.io`)


1. [Checkout](http://git-scm.com/docs/git-checkout) the `source` branch:

        git checkout source

   In case this command fails, you have unstashed changes laying around, which you should either
   stash ([`git stash`](http://git-scm.com/docs/git-stash)) or drop completely
   ([`git reset --hard`](http://git-scm.com/docs/git-reset), be careful with this command!).

   If you do **not** see folders like e.g. *_assets*, *_projects*, etc. (with a preceding underscore)
   you are probably in the `master` branch!

2. Get all upstream changes:

        git fetch --all --prune
        git pull

   This fetches all changesets from the
   [_upstream_ JLESC website repository](https://github.com/JLESC/jlesc.github.io) to your local
   copy and updates your checked out `source` branch to the latest _upstream_ state.


## Starting Contributions

Here we describe the recommended workflow of adding your changes to your fork and getting them
into the upstream repository and finally onto the official website.

We strongly encourage everybody to follow this workflow closely!

From now on, it is assumed you are in your local copy (e.g. in `$HOME/projects/jlesc.github.io`)
and it is up to date according to the procedure [above](#Update-Your-Local-Copy).

1. [Create](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) a _feature_
   branch to contain your changes.  
   Chose a descriptive but short name, e.g. `feature/my-latest-paper`, `feature/project-awesome` or
   `fix/bibtex-typos`:

        git checkout -b feature/my-latest-paper

2. <a name="add-content"></a>Add new content, fix existing or add missing 

    1. Make yourself familiar with _Markdown_ and the _Liquid_ template language used throughout
       this project: [[Adding/Modifying Content|Adding/Modifying Content#markdown-language]].

    2. Read [[Adding Pages]], such as for a _project_, _software_ or _event_.  
       If you are not familiar with markdown, just look at existing entries: It is easy.

    3. Read [[Adding Publications|Adding-Modifying-Content#publications]].  
       Adding a new or missing publication to the list is easy as adding a _BibTeX_ entry to the
       _BibTeX_ file.

    4. Read [[Adding People|Adding-Modifying-Content#people]].  
       Adding yourself to the list of participants.

3. <a name="commit-changes"></a>[Add](http://git-scm.com/docs/git-add) your changes to Git and
   [commit](http://git-scm.com/docs/git-commit) them as you go:

        git add -A
        git commit --signoff

   A text editor (defaults to `$EDITOR`) will open querying you to enter a [short but descriptive
   commit message](http://chris.beams.io/posts/git-commit/#seven-rules) (read this link!).

4. _(optional)_  
   Read [[Testing Locally]] to see how you can view and test the website including your changes
   locally on your computer.

5. When you are done, [push](http://git-scm.com/docs/git-push) your branch with your changes to
   your fork on _GitHub_:

        git push -u my_fork feature/my-latest-paper

   The `-u` flag will tell Git that the _remote tracking branch_ of the local `feature/my-last-paper`
   branch is in the `my_fork` remote repository.
   That way, you do not have to type it out each time you update this branch.
   A simple `git push` while being on that branch locally will do.

6. Go to the [official JLESC website repository](https://github.com/JLESC/jlesc.github.io) while
   being logged into _GitHub_.  
   A notification should be displayed offering you to open a pull request (PR) from the branch you
   just pushed onto the [`source` branch](https://github.com/JLESC/jlesc.github.io/tree/source).

   In case no such notification pops up, you can create a pull request manually:

   1. Go to your fork on _GitHub_.

   2. Select your newly pushed branch, e.g. `feature/my-latest-paper`

   3. Click '_New pull request_'

   4. Review the changes and formulate a descriptive pull request subject and message.  
      _GitHub_ will prefill it with a commit message.

   5. Open the Pull Request by clicking on '_Create pull request_'.

7. Wait for one of the admins to merge your PR and see your content online.

   Meanwhile, [Travis](https://travis-ci.org/JLESC/jlesc.github.io/pull_requests) will try to build
   the website containing your changes to ensure your changes did not break anything important.

   Also, make sure the PR on GitHub is "green" as shown in the following
   screenshot:

   ![](images/pr_green.png)

   In case your PR branch needs an update, _GitHub_ will tell you by offering a
   notification and button to do so:

   ![](images/pr_grey.png)

   Just click on 'Update branch' and the admins will be able to merge your PR. 

   Please, respond and follow any comments and remarks the admins do on your pull request.

8. Thank you very much for your contribution! :+1:
