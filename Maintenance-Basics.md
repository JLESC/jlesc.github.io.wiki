## Understanding Building Blocks

As everything is based on _Jekyll_, maintainers are strongly adviced to read and understand the [Jekyll documentation](http://jekyllrb.com/docs).
Especially the chapters on [structure](http://jekyllrb.com/docs/structure/) and [variables](http://jekyllrb.com/docs/variables/).
This includes good knowledge of the [Liquid templating language](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers).

### Layouts

Layouts define the general layout of the generated HTML pages and can be nested.
It's probably best to explain with an example:
[`_layouts/page.html`](https://github.com/JLESC/jlesc.github.io/blob/source/_layouts/page.html) and [`_layouts/default.html`](https://github.com/JLESC/jlesc.github.io/blob/source/_layouts/default.html)

Whenever a file (i.e. [`about/index.md`](https://github.com/JLESC/jlesc.github.io/blob/source/about/index.md)) defines the `page` layout in its [[YAML front matter]], `_layouts/page.html` is used.

Here, "_used_" means, that the content of the file (i.e. everything below the YAML front matter) is set to the `page.html`'s `content` variable, thus inserted by _Liquid_ whereevery `{{ content }}` is used.
Also all other _Liquid_ tags are evaluated, e.g. additional [_partials_](#partials) included and other variables' values inserted.

In case the YAML front matter of the layout defines another layout (as in the case of `page.html`), the other layout is used and the fully extended content of the `page` layout is set to the `content` variable of the _outer_ layout, i.e. `default`.

The `default` layout defined in `default.html` provides the root of a HTML document and has no YAML front matter defined, thus it is also the root layout for all pages and layouts specifying `default` as their layout in the YAML front matter.

### Partials

_Partials_, in the wording of web designers, are small logical blocks of HTML templates usable throught a project.
From a programmer's perspective, these can be seen as global, free floating methods/functions.

Here, they reside in `_includes`, are sometimes also called _includes_ and are accessible via the _Liquid_ tag `include`:

    {% include path/to/partial.html %}

(this places the content of `_includes/path/to/partial.html` wherever this _Liquid_ tag is used)

The full set of _Liquid_ tags, filters and variables can be used, allowing for complex conditional rendering of a page's content.
For a more complex example see [`_includes/post/date.html`](https://github.com/JLESC/jlesc.github.io/blob/source/_includes/post/date.html).


## Important Building Blocks

### Modifying Navigation Bar

The top navigation bar is constructed in [`_includes/header.html`](header_partial) with the help of a few partials residing in [`_includes/navs`](navs_partials_dir).

The actual navigation links are constructed according to [Twitter Bootstrap][twbs_navs] and conditionally styled with some [Liquid Tags][liquid_tags].

[header_partial]: https://github.com/JLESC/jlesc.github.io/blob/source/_includes/header.html
[navs_partials_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_includes/navs
[twbs_navs]: http://v4-alpha.getbootstrap.com/components/navbar/
[liquid_tags]: https://github.com/Shopify/liquid/wiki/Liquid-for-Designers
