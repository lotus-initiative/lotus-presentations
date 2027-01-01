# lotus-presentations

Talks and posters about the [LOTUS initiative](https://lotus.nprod.net/), published as a
[Quarto](https://quarto.org/) website at <https://lotus.nprod.net/lotus-presentations>.

## Layout

- `<date>_<EVENT>.qmd`: metadata and page for one event. `index.qmd` lists them and maps those with a `location`.
- `<date>_<event>/`: the slides or poster (PDF, or reveal.js HTML built from AsciiDoc).
- `_cache/geocache.json`: coordinates of known locations. A new location is looked up on Nominatim and added here.
- `copy_dirs.sh`: copies the top-level directories into `_site/`, as Quarto only renders the `.qmd` files.

## Build

Requires [uv](https://docs.astral.sh/uv/) and the Quarto CLI.

```bash
bash copy_dirs.sh
uv run quarto render
bash copy_dirs.sh
```

The first copy creates `_site/`, where `index.qmd` writes its map. The second restores anything the render removed.
`.github/workflows/publish.yml` runs the same steps and deploys `_site/` to GitHub Pages on each push to `main`.

`20210401_rfmf/` and `20211004_inpchem/` hold AsciiDoc slides. After editing them, rebuild their `index.html` with
Docker from inside the directory:

```bash
bash build.sh
```

## Add a presentation

Put the files in a new `<date>_<event>/` directory, then copy an existing `.qmd` and edit its metadata and links.
