The _LaTeX Report Generator_ is a little, handy script for converting the project pages in `_projects` to _LaTeX_ files ready to be used for the annual JLESC activity report.

Again:
> Read the source, Luke

The final output will be placed in `latex_out` and a simple execution of

    latexmk -pdf report_YYYY

where `YYYY` is the current year, will produce the PDF.