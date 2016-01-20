## Code Highlighting

Syntax highlighting of source code snippets is supported via Jekyll's `highlight` tag:

    {% highlight <lang> %}
    beautiful source code
    {% endhighlight %}

where `<lang>` is one of the [languages supported by Rouge](http://rouge.jneen.net/).

Further details on that in [Jekyll's Documentation][jekyll_highlight].

[jekyll_highlight]: http://jekyllrb.com/docs/posts/#highlighting-code-snippets


## Cross-Referencing other Posts/Pages

For cross-linking other posts and pages on this site, use the `post_url` tag:

    {% post_url [<subdir>/]<post> %}

[Details here](http://jekyllrb.com/docs/templates/#post-url).


## Cite and List Publications

Any publications listed in the main _BibTeX_ file in `_bibliography/jlesc.bib` can be used for
citation on all pages and posts.

    {% cite <IDENTIFIER> %}

e.g. `{% cite Nievergelt1964 %}`.
The _BibTeX_ identifier is also shown on the rendered HTML page in the grey box right of an entry.

To list all cited publications at the end of the page, add

    {% bibliography --cited %}

    
## Images

Images should be placed in the [`_assets/images`][assets_img_dir] folder to be processed by the
[jekyll-assets plugin][jekyll_assets].

To include an image at a specific position on a post or page, use the _jekyll-assets_'s liquid tags:

    {% image 'kittens.png' %}

For better looks and layout you might want to add specific CSS classes to the images as they are
defined by [Twitter Bootstrap][twbs_images]:

    {% image 'kittens.png' class:"img-fluid img-circle" %}

[twbs_images]: http://v4-alpha.getbootstrap.com/content/images/


[assets_img_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_assets/images
[jekyll_assets]: https://github.com/jekyll/jekyll-assets


## Include other HTML Files

To include a file from the [`_includes`](includes_dir) folder, simply use

    {% include <file> %}

To pass additional arguments, which can be used by the included file, add `key="value"`.
For example

    {% include asides/github.html username="Parallel-in-Time" %}

See [the Jekyll Documentation](http://jekyllrb.com/docs/templates/#tags) for details.

[includes_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_includes
