# HORIZONS

Website and interactive maps for the **HORIZONS: Foster Care and Aged Out Youth Wellbeing Initiative** at the University of Miami, Responsible Data Analytics Hub, School of Education and Human Development.

## What is here

- **`index.html`** is the website. It has sections for vision and mission, about, the interactive map, members (faculty and students), publications, and events. The map is embedded on the page and also opens on its own.
- **`horizons-ecosystem.html`** is the four-tab interactive map: topic landscape, ecosystem of disciplines and topics, scholars and their interdisciplinary ties, and the scholarly network.
- Supporting maps: `child-welfare-topic-map.html` (topic landscape) and `horizons-priority-ballot.html` (priority activity).

## Edit the content

Open `index.html` and scroll to the script near the bottom. The editable lists are clearly marked:

- `FACULTY` — name, cluster (A to I), role, optional Google Scholar id, and lead or backbone flags.
- `STUDENTS` — name, program, role. Placeholders are in place; replace them with real names.
- `PUBLICATIONS` — year, authors, title, venue. Replace the placeholders with real citations.
- `EVENTS` — date, title, location, description.

Change an array and the page updates. There is no build step. The vision, mission, about, and pillar text lives directly in the page markup in those sections.

## View it

- **Locally:** open `index.html` in any browser. The map loads from `horizons-ecosystem.html` in the same folder, so keep the files together. An internet connection loads the display fonts; without one the site still works with system fonts.
- **Live:** publish on GitHub Pages (below).

## Publish on GitHub Pages

1. Create a repository, for example `horizons`.
2. Upload all files to the repository root.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/root` folder, then **Save**.
5. Wait about a minute. The link appears at the top of the Pages settings, `https://<your-org>.github.io/horizons/`.
6. Share that link. The site opens at `index.html`, and the map is one section within it.

## Notes

Disciplinary placements, per-person topics, and citation totals in the map are a working draft built from public profiles, not a survey of members. Corrections are welcome; send changes to the initiative lead and the map will be regenerated.

## Credits

Responsible Data Analytics Hub, School of Education and Human Development, University of Miami. Framework: the Three Horizons Model, Synthesize, Experiment, Translate.
