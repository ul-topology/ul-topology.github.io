# UL Lafayette Topology Seminar

The website of the topology seminar at the University of Louisiana at Lafayette: the current schedule, an archive back to Spring 2008, an index of speakers, and the topology editions of the Lloyd Roeling conference.

It is a [Hugo](https://gohugo.io/) site. All the talks live in YAML files under `data/`; the pages are generated from them.

## Building

Hugo 0.168 (extended) or later.

```
hugo server    # preview at http://localhost:1313, rebuilds as you edit
hugo           # write the site to public/
```

Links are relative, so `public/` can be copied to any folder on a web server.

## Adding a talk

Add a record to the semester's file in `data/seminar/`:

```yaml
  - date: 2026-12-11
    title: 'A proof of the Riemann hypothesis using homotopy theory'
    speaker: 'FirstName LastName'
    affiliation: 'UL Lafayette'
    abstract: |-
      First paragraph of the abstract.

      Second paragraph.
```

Only `date` is required. A record with no `title` (a holiday, say, with just a `note`) shows on the front page but not in the archive. Other fields:

| Field | Meaning |
|---|---|
| `time`, `location` | Only when they differ from the semester's regular meeting |
| `format: 'zoom'` | Shows "on Zoom" |
| `note` | A line under the speaker |
| `slides` | A link to slides |
| `role`, `source` | Kept for the record; not shown |

Math goes between dollar signs, as in `$E_\infty$-ring`. It is turned into HTML when the site is built. If a talk uses TeX the site has no rule for, `hugo` prints a warning and that page falls back to KaTeX; the rules are in `layouts/_partials/math.html`. Straight quotes are curled automatically.

After adding a talk, open its page in `hugo server` and expand the abstract to see that it looks right, especially if it has math or quotation marks. If some math comes out badly, it may have to be written differently in the YAML.

## Starting a semester

Create `data/seminar/YYYY-1-spring.yaml` or `YYYY-2-fall.yaml`:

```yaml
term: Spring
year: 2027
meeting: '1:00–2:00 on Fridays in MDD 208'
entries:
  - date: 2027-01-22
    ...
```

The front page shows the academic year of the newest file; the archive and speakers pages pick it up as well.

## Where things are

| | |
|---|---|
| `data/seminar/` | One file per semester |
| `data/lloyd-roeling/` | One file per conference |
| `data/speakers.yaml` | Name variants and sort order for the speakers page |
| `layouts/`, `static/css/site.css` | Templates and style |
