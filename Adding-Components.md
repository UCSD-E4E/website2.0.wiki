# Adding Publications
1. Open [_bibliography/publications.bib](_bibliography/publications.bib) in [JabRef](https://www.jabref.org/).
2. Add the new publication using the correct classification
    1. Books should use `@Book`
    2. PhD theses should `@PhdThesis` with `type` set to `PhD Thesis`
    3. MS theses should use `@MastersThesis` with `type` set to `MS Thesis`
    4. Patents should use `@Patent` with `number` set to the full US Patent number (e.g. `US0123456789`)
    5. Book chapters should use `@InBook`
    6. Conference papers should use `@InProceedings`
    7. Journal articles should use `@Article`
    8. All papers should include their abstract and keywords.
    9. All papers should include their DOI reference (if available).
    10. Where possible, include the non-DOI permalink to the article in the `url` field.
    11. If a copy is available on arXiV, please include the arXiV identifier in the `preprint` field.
3. Commit the updated `.bib` file and push to `main`

# Adding Expeditions
1. Open [_data/expeditions.yml](_data/expeditions.yml) in VS Code.
2. At the end of the file, add the following:
```
- project: {project_name}
  location: {expedition_location}
  date: {YYYY-MM}
  year: {YYYY}
  month: {MMMM}
  lead:
    - {lead1}
    - {lead2}
  people:
    - {member1}
    - {member2}
    - {member3}
# below fields are optional
  link: {URL to blog post/news about expedition}
  media:
    - {public links to published image/video galleries}
  data:
    - {links to dataset, can be private}
  properties:
  # for internal use only, see developers for more information
```
3. Commit the updated `.yml` file and push.

