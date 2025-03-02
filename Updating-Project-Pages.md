# Adding publications to project page
1. Ensure a .bib file exists in `website2.0/_bibliograpy` for the project.
2. Insert the following markdown blob into the page where you want the publications list to show up
```
{% bibiography --file ${BIB_FILE} %}
```
where the `${BIB_FILE}` is the path relative to `website2.0/_bibliography` of the bib file you want to use for this page.