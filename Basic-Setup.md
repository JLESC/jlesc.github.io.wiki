To contribute to the JLESC website, only a few very basic things are required on your computer:

* Linux or _OSX_ operating system.

  :exclamation: Windows is not tested and will most likely mess things up. :exclamation:

* [Git](https://git-scm.com)

* your favourite plain text editor <sup>[1](#footnote-one)</sup>  
  potentially with [Markdown](https://en.wikipedia.org/wiki/Markdown) and [YAML](https://en.wikipedia.org/wiki/YAML) support (i.e. syntax higlighting)

For people contributing on a regular basis or handing in larger changes, we strongly recommend setting up a local environment to [[test the site locally|Testing Locally]].


## Preparations

These steps are usually only required to be done once (unless you really mess something up :wink:).

### In the Web Browser

1. [Get a _GitHub_ account.](https://github.com/join) (if you don't have one yet)  
   It is free and no hidden costs are burried.

2. Log into your _GitHub_ account.  
   All following steps are assuming you are logged in.

3. [Fork the JLESC website repository](https://github.com/JLESC/jlesc.github.io/fork) to your account.

   This creates a non-synchronised copy of the website repository in your account.


### On your Computer

1. [Configure SSH](https://help.github.com/articles/generating-ssh-keys/)  
   We strongly encourage people to use SSH and **NOT** HTTPS!

2. Find yourself a nice place on your computer for the JLESC website repository to live in, e.g. `$HOME/projects`:

        cd $HOME/projects

3. Clone the JLESC website repository:

        git clone git@github.com:JLESC/jlesc.github.io
        cd jlesc.github.io
        git remote rename origin upstream


4. [Setup Git user name and email](https://help.github.com/articles/set-up-git/#setting-up-git)  
   For the sake of clarity and to avoid confusion with your colleagues, please use your real (full) name (as you do on papers) and your email address of your official JLESC affiliation (i.e. ANL, JSC, etc.) for `user.name` and `user.email`:

        git config --local user.name "Robert Speck"
        git config --local user.email "r.speck@fz-juelich.de"

5. Configure your personal fork:

        git remote add my_fork git@github.com:<YOUR_GITHUB_USERNAME>/jlesc.github.io

   Hopefully, it is obvious that you replace `<YOUR_GITHUB_USERNAME>` above with your actual _GitHub_ username, i.e. [`torbjoernk`](https://github.com/torbjoernk)

   You will use the _upstream_ repository (Git know it as `upstream`) to receive updates and your own fork (Git will know it as `my_fork`) to push your changes and additions to.


As stated above, these steps should only be required once.
To contribute, read on the [[Contributor's Workflow]].


<hr />

<a name="footnote-one">1</a>: In general it is also possible to add and modify the content without leaving _GitHub_ and the comfort of the web browser.
  However, we will not discuss this option here as we advice against it.
