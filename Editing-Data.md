A small drawback of static site generators is the absence of a "real" database engine (e.g. relational DBs such as MySQL).  
_Jekyll_ provides the use of a _data_ directory (`_data`) with custom database files in the YAML format.

The content of each these files is accessible via [[_Liquid_ variables|Markup Language#liquid-variables]] `site.FILENAME`.

Some of the databases are used for validation to prevent typos resulting in silent errors when building the site.
This is mostly the case for the event categories (`_data/event_kind.yml`), people's positions (`_data/positions.yml`) and project statuses (`_data/project_statuses.yml`).  
Others are used for a uniform display of recurring names, such as JLESC's partners (`_data/institutes.yml`).  
And finally, some are actual databases such as people (`_data/people.yml`) and visits (`_data/visits.yml`).

For the actual data format, please see the comment at the top of each of the data files.
Please, make yourself familiar with the [YAML syntax][yaml_syntax].

These are the data files and their purpose:

| File                            | Purpose |
|---------------------------------|---------|
| `_data/event_kind.yml`          | list of event categories used in an [[event's meta data|Editing Events]] |
| `_data/institutes.yml`          | list of institutes/partners in JLESC |
| `_data/people.yml`              | database of [[researcher participating in JLESC|Editing People]] including some meta information such as affiliation, position at home institute, research interests and email address |
| `_data/positions.yml`           | list of valid positions of people at their home institute |
| `_data/project_states.yml`      | list of valid project states, such as "_in preparation_", "_running_" or "_finished_" |
| `_data/topics.yml`              | list of official research topics/fields in JLESC |
| `_data/visits.yml`              | database of [[research visits|Editing Visits]] from one _JLESCee_ to another _JLESCee_ |


[yaml_syntax]: https://en.wikipedia.org/wiki/YAML#Newlines_folded
