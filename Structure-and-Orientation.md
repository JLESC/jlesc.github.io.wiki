There is a specific structure to the sources of the website you need to understand before you can edit and add your own content.
Most of the time, it should be fairly straight forward to wrap your head around it.

## Structure

The site is ordered into a few general topics: **News**, **Events**, **Projects** and **Software**.

Each of these topics has an own directory where new content is placed based on certain templates:

| Topic    | Directory                               | Template                 |                           |
|----------|-----------------------------------------|--------------------------|---------------------------|
| Events   | [`_events_past`][events_past]           | `event_past_page`        | [[Help|Editing-Pages#editing-events]]   |
|          | [`_events_upcoming`][events_upcoming]   | `event_upcoming_page`    | [[Help|Editing-Pages#editing-events]]   |
| News     | [`_posts`][posts]                       | `news_post`              | [[Help|Editing-Pages#editing-news]]     |
| Projects | [`_projects`][projects]                 | `project_page`           | [[Help|Editing-Pages#editing-projects]] |
| Software | [`_software`][software]                 | `software_page`          | [[Help|Editing-Pages#editing-software]] |

Read about the short and few details on [[Basic Editing Knowledge]].

In addition, there is a special _data directory_, [`_data`][data_dir], providing site-wide databases.
Read the details in [[Editing Data]].

[events_past]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_past
[events_upcoming]: https://github.com/JLESC/jlesc.github.io/tree/source/_events_upcoming
[posts]: https://github.com/JLESC/jlesc.github.io/tree/source/_posts
[software]: https://github.com/JLESC/jlesc.github.io/tree/source/_software
[projects]: https://github.com/JLESC/jlesc.github.io/tree/source/_projects
[data_dir]: https://github.com/JLESC/jlesc.github.io/tree/source/_data
