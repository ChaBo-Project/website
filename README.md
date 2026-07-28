# ChaBo Website

This repository publishes the public ChaBo website at:

https://chabo-project.github.io/

The site is split into two parts:

- `/` is the public landing website, rendered by GitHub Pages/Jekyll from
  `index.html`, `_config.yml`, `_layouts/`, and `assets/`.
- `/docs/` is the technical documentation website, generated with MkDocs
  Material from the Markdown source in `_mkdocs/`.

## Build The Technical Docs

Install the MkDocs dependencies:

```bash
python3 -m pip install -r _mkdocs/requirements.txt
```

Build the static documentation site:

```bash
mkdocs build --strict --clean
```

The generated output is written to `docs/` so GitHub Pages can serve it from:

https://chabo-project.github.io/docs/
