In general and as long [Travis-CI][travis] is operational, no specific actions have to be conducted beside pushing to the `source` branch.  
Nevertheless, manual deployment is still possible.

## Automatic Deployment via Travis-CI

As soon as a commits have been pushed to the [`source` branch][source_branch], Travis is informed by GitHub and will start to build the site and push the generated site on the
[`master` branch][master_branch] for deployment.

The actual procedure is implemented via the Travis configuration in `.travis.yml` and the [`jgd` gem][jgd_gem].


## Manual Deployment (option of last resort)

As long you have write access to the [`master` branch][master_branch], deployment is simple as running

    bundle exec jgd --branch=master --url=git@github.com:JLESC/jlesc.github.io

in the root of the project.


[travis]: https://travis-ci.org/JLESC/jlesc.github.io
[source_branch]: https://github.com/JLESC/jlesc.github.io/tree/source
[master_branch]: https://github.com/JLESC/jlesc.github.io/tree/master
[jgd_gem]: https://github.com/yegor256/jekyll-github-deploy
