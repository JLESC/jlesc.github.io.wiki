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