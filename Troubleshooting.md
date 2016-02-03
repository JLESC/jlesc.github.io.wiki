## Liquid Exception: "\xE6" on US-ASCII

In case you get something like the following output when running _Jekyll_:
```
$ jekyll serve --watch
Configuration file: /path/to/jlesc.github.io/_config.yml
            Source: /path/to/jlesc.github.io
       Destination: /path/to/jlesc.github.io/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
                    "\xE6" on US-ASCII
  Liquid Exception: "\xE6" on US-ASCII in _includes/head.html, included in _layouts/default.html
jekyll 3.0.1 | Error:  "\xE6" on US-ASCII
```
then your `LC_ALL` environment variable is set to some non-unicode value, e.g. `POSIX`.

**Solution**: Make sure your _locale_ environment variables (i.e. `LC_ALL`, `LANG`, `LANGUAGE` and `LC_CTYPE`) are all set to a `UTF-8` variant, e.g. `en_US.UTF-8` or `de_DE.UTF-8`.

For bash-compliant shells this can be done with `export LC_ALL=en_US.UTF-8` as a separate command before running _Jekyll_ or command specific by prepending the _Jekyll_ command: `LC_ALL=en_US.UF-8 jekyll serve --watch`.


## Error: Address already in use - bind(2) for 127.0.0.1:4000

**Reason**:  
Another process on the system -- might be another Jekyll in another terminal session you forgot about -- is already listening on port 4000, thus _Jekyll_ is not able to bind itself to that port to start the local webserver.

**Solution**:

1. Make sure, no other _Jekyll_ service is already running.  
   E.g. with this command:

        for pid in $(ps cax | grep ruby | grep -o '^[ ]*[0-9]*'); do [[ $(cat /proc/$pid/cmdline | grep jekyll) ]] && echo "jekyll is running"; done

2. Even when no other _Jekyll_ instance is running, other processes might listen to port 4000, thus the easiest way is to tell _Jekyll_ to listen to another port.  
   Just add `--port 9000` to the command line starting _Jekyll_:

        bundle exec jekyll serve --watch --incremental --port 9000


## I'am an admin and cannot push to the _source_ branch!

You have merged a PR of some contributor and want to push the changes to the _source_ branch so they can go online.
But doing so, `git` fails with a message similar to this one:
```
$ git push
Counting objects: 2, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 240 bytes | 0 bytes/s, done.
Total 2 (delta 1), reused 0 (delta 0)
remote: error: GH006: Protected branch update failed for refs/heads/source.
remote: error: Required status check "continuous-integration/travis-ci" is expected
To git@github.com:JLESC/jlesc.github.io
 ! [remote rejected] source -> source (protected branch hook declined)
error: failed to push some refs to 'git@github.com:JLESC/jlesc.github.io'
```

**Reason**:  
You have some other commits in your _source_ branch, which are not covered by the PR and thus not tested by _Travis_.

We have configured the repository to only accept commits which have been successfully tested.

**Solution**:

1. Backup or delete your _source_ branch:

        git branch -M source old_source  # backup

   or
   
        git branch -D source  # delete !!!

2. Update your local copy and checkout the _source_ branch again

        git fetch --all --prune
        git checkout -t upstream/source

Now make sure the PR you want to merge is "_green_" for _Travis_ (i.e. _Travis_ built it successfully) and also
"_green_" for _GitHub_:

![](images/pr_green.png)

Now you can [[merge the PR and push it|Maintainer's Workflow#merge-pr]]. That should work now.
