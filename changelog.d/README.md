# Changelog fragments

This project uses [towncrier](https://towncrier.readthedocs.io/) to build `CHANGELOG.md`.

Add a Markdown news fragment in this directory for each user-visible change, named
`<issue-or-PR-number>.<type>.md`, where `<type>` is one of:

- `security` — security fixes
- `removed` — removed features
- `deprecated` — deprecations
- `added` — new features
- `changed` — behaviour changes
- `fixed` — bug fixes

For example, `97.added.md` describes a new feature from issue/PR 97.

To preview or build the changelog:

```bash
towncrier build --draft --version X.Y.Z
towncrier build --version X.Y.Z
```

The generated `CHANGELOG.md` is picked up by the release workflow to produce GitHub release notes.
