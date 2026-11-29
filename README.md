# Independent Research topic directory

[**Open How Many Cats?**](https://captainseajack.github.io/how-many-cats/) — Compare two images using picture rulers.

This repository publishes the root directory at `https://captainseajack.github.io/`.

Every individual research topic remains in its own GitHub Pages repository. This site contains only the topic names, short descriptions, dates, and links.

## Add a topic

Open `_data/topics.yml` and append:

```yaml
- title: "Topic headline"
  summary: "One-sentence description of the research."
  url: "https://captainseajack.github.io/repository-name/"
  label: "Public policy"
  updated: 2026-11-04
```

Entries appear in the same order used in the YAML file. Put the newest or most important topic first.

## Change the directory title

Edit `_config.yml`. The page layout and colors are in `index.html` and `css/style.css`.
