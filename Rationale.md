## Why Static Page Generator and not Wordpress?

All dynamic content management systems (CMS) such as _Wordpress_, _Joomla_, _Drupal_, _Typo3_, etc.
have one thing in common: They are server side applications running at all times proxied through the
actual web/http server.

This induces one important and huge obligation: Keeping the CMS software up to date patching
repeatedly occuring security bugs.

Websites produced by a static page generator, such as _Jekyll_, are served directly by the web
server.
Thus, there is no additional server side software running, which needs to be kept up to date.

In addition, editing content on a CMS based website requires setup and management of user accounts.
In most cases there is no intrinsic way of reviewing modifications of account holders before them
going public.

With sticking to GitHub's pull requests, everybody (worldwide) can add content, however, only
those pull requests accepted by the maintainers of the website repository will make its way onto
the public website.


## Why _Jekyll_ and not <FOO>?

The main creator of the JLESC website, @torbjoernk, was already familiar and experienced with
_Jekyll_ and nobody cared to evaluate alternatives.

Nevertheless, _Jekyll_ is actively developed and has a large community with loads of guides and
help.
