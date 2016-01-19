All Markdown files have to start with a _YAML Front Matter_, a block of
[YAML](https://en.wikipedia.org/wiki/YAML) formatted data encloused by lines of three dashes.


### Special YAML Entries

If you don't need one of the given YAML field, leave it empty or remove it.


#### `subnavbar`
Some pages have a `subnavbar` entry in their YAML header.
This field is used as an identifier in the dropdown subnavigation, such as used by the _Research_
dropdown navigation.
You will want to give a short unique identifier here.
We strongly recommend using lower-case alpha-numeric words (i.e. no white spaces) only!


#### `date` and `update`

The `date` of a page is the datetime of its first creation and `update` should be set and updated
to the current datetime whenever updates are made to that page.
A datetime is always of the form:

    YYYY.MM.DD HH:MM:SS +ZZZZ

where `+ZZZZ` is the time zone in `HHMM` notation relative to UTC.
For DST (daylight saving time) in Europe/Berlin, this would be `+0200` and for DST in Los Angeles
`-0700`.

Applies to all posts and pages.


#### `footer`

A boolean value to specify, whether the author, date of creation and date of last update should be
visible at the end of the page.

Applies mostly to news entries.


#### `short_desc`

Some pages can have a `short_desc` field.
The text entered here will show up on the overview pages, e.g. for projects or software.
