## Preparations

1. Read and follow [[Testing Locally]]!

   This includes the setup of Ruby and the ability to build and inspect the website locally!

2. Add the pull request Git refs to your local Git clone.

   In your local copy of the website (e.g. in `$HOME/projects/jlesc.github.io`), as you have set
   up according to [[Basic Setup]], edit `.git/config` and find the section for the `upstream`
   repository and adjust it to match the following:

        [remote "upstream"]
          url = git@github.com:JLESC/jlesc.github.io
          fetch = +refs/pull/*:refs/remotes/upstream/pr/*
          fetch = +refs/heads/*:refs/remotes/upstream/*

   The important part is the first `fetch`-line.
   This allows you to checkout the changeset of a pull request locally without adding the source
   repository of the PR, i.e. the contributor's fork, as a remote.

3. _(optional but handy)_  
   [Alias](https://git-scm.com/book/tr/v2/Git-Basics-Git-Aliases) `git fetch` to
   `git fetch --all --prune`, at least for this repository.

4. _(optional but strongly recommended)_  
   Make sure your GPG keys are working with Git for
   [GPG-signed commits](https://git-scm.com/book/uz/v2/Git-Tools-Signing-Your-Work#Signing-Commits).

   That way we can always make sure the sources of the JLESC website are genuine.


## A New Pull Request is Created

Whenever some contributor creates and opens a pull request (PR), you - the maintainer of
jlesc.github.io - is asked for action! \*_hurray_\*
We advice you to follow these steps closely to avoid future issues.

0. Check, whether the contributor has followed the advised steps in "[[Contributor's Workflow]]"
   including the naming of branches.

1. Wait for _Travis_ to build and test the PR!

   You will see some basic information alongside the PR whether the build is currently running
   (orange dot), has successfully finished (green checkmark) or failed (red cross).

2. Inspect the Build

   1. **orange dot**  
      Wait and keep reloading every few minutes.

      In general, it should not take _Travis_ more than two to three minutes to complete the build.

   2. **red cross**  
      Inspect the build log for errors!

      On the PR's page you will find a link to _Travis_' output for further inspection.

      Once you identified the error, comment on the PR and ask the contributor for a fix and stay
      tuned to help him/her out.

   3. **green checkmark**  
      Inspect the build log for suspicious output!

      Never trust your contributors!

We now assume, the build has succeeded!

:exclamation: Before merging the PR, you should inspect and test it locally :exclamation: 

3. On your computer

   1. Update all refs (see also [point 2 of the preparations](#preparations)):

            git fetch --all --prune

   2. Checkout the `source` branch:

            git checkout source

   3. Make sure nothing lays around:

            git status

      Should tell you everything is clean.

   4. Update the `source` branch:

            git pull

   5. <a name="merge-pr"></a>Try-merge the PR:

            git merge --no-commit --no-ff --log upstream/pr/<PR_NUMBER>/head

      The `PR_NUMBER` is the issue number of the pull request as displayed by _GitHub_.

      This will merge the full changeset of the PR into your local source branch without committing
      it.
      Thus, you will be able to inspect the changes and potentially fix some minor issues not worth
      bothering the contributor with, e.g. minor whitespace mistakes in `_bibliography/jlesc.bib`.

   6. Inspect the changelog and diff of all commits in the PR for any wanky lines!

      Minor typos or whitespace inconsistencies you should fix yourself.
      Bigger issues you should report back to the contributor by commenting on the PR.

   7. Build, run and test the site locally:

            bundle exec jekyll serve --watch --incremental --trace

      Open your browser at http://127.0.0.1:4000/.

   8. Assuming everything's fine, now either commit the merge locally and push it to _GitHub_ or merge it on _GitHub_ itself (see 4.i):

            git commit --signoff -S
            git push

      :exclamation: In case the PR isn't fine yet or you have merged on _GitHub_, **ABORT THE MERGE**

            git merge --abort

4. Go back to the PR's site on _GitHub_

   1. Merge or Comment

      Depending on the outcome of the previous point, you either merge the PR or abort the
      merge as the contributor has to fix some issues.

      1. Everything's fine, click that "_merge_" button.

      2. Contributor has to fix things and update the PR, tell him what to do by leaving a comment on the PR.