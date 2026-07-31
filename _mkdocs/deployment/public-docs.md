# Public Documentation

The public ChaBo documentation is served from the organization GitHub Pages
repository:

[https://chabo-project.github.io/docs/](https://chabo-project.github.io/docs/)

## Source and Output

Documentation source belongs in:

```text
ChaBo-Project/chabo-microservices
docs/
mkdocs.yml
```

The generated static site is committed to:

```text
ChaBo-Project/ChaBo-Project.github.io
docs/
```

This keeps `chabo-microservices` as the source repository while reusing the
existing organization Pages site. Do not enable a separate GitHub Pages site for
`chabo-microservices` unless the project intentionally changes the public URL
strategy.

## Update Flow

1. Edit Markdown files under `docs/` in `chabo-microservices`.
2. Run `mkdocs build --strict --clean`.
3. Copy the generated site output into `ChaBo-Project.github.io/docs/`.
4. Open a pull request in `ChaBo-Project.github.io`.
5. Merge the pull request to publish the updated static site.

The UAT documentation workflow is separate. It builds from the `development`
branch and deploys to the UAT server.
