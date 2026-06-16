# Marketplace Publishing

CortexPrism plugins and agents can be published to the CortexPrism Marketplace for discovery and installation.

## Publishing Channels

- Web UI: `https://cortexprism.io/marketplace/publish/plugin`
- API: `POST https://cortexprism.io/api/marketplace/plugins`
- CLI consumption: `cortex marketplace install plugins/<slug>`

## Pre-Submission Checklist

- Public repository is available.
- `manifest.json` is complete and valid.
- `README.md` explains purpose, installation, configuration, usage, and permissions.
- `LICENSE` is present.
- `.gitignore` excludes secrets and generated files.
- `CHANGELOG.md` is updated.
- Version follows SemVer.
- Git tag matches the version, for example `v1.0.0`.
- Plugin loads locally with `cortex plugins install ./my-plugin/manifest.json`.
- Plugin enables locally with `cortex plugins enable my-plugin`.
- `cortex plugins verify my-plugin` passes.
- Screenshots are 1280x720 PNG where applicable.
- Icon is 256x256 PNG or SVG where applicable.
- GitHub topics include `cortex-plugin`, plugin kind, and category keywords.
- `AI.md` and manifest AI disclosure are included when AI tools assisted.

## Review Process

Marketplace review generally follows:

```text
submitted -> pending review -> approved or changes requested -> published
```

Published versions are immutable. To change code, publish a new version.

Review checks commonly include:

- Manifest validity.
- Permission reasonableness.
- No hardcoded secrets.
- Clear user documentation.
- Working local install and enable flow.
- SemVer correctness.
- Security posture for filesystem, shell, network, and database access.
- AI disclosure completeness when applicable.

## Versioning

Use SemVer:

- Patch for bug fixes.
- Minor for backward-compatible features.
- Major for breaking changes.
- Pre-release identifiers for early builds, for example `1.2.0-beta.1`.

Breaking changes should include:

- Migration notes.
- Config changes.
- Removed capabilities.
- Permission changes.
- User-visible behavior changes.

## CI/CD Example

A typical plugin release workflow:

1. Run tests and local verification.
2. Update `CHANGELOG.md`.
3. Update manifest version.
4. Commit changes.
5. Tag `v<version>`.
6. Push branch and tag.
7. Publish through marketplace form or API.

## Marketplace Install UX

Users install approved plugins with:

```bash
cortex marketplace list
cortex marketplace install plugins/<slug>
cortex plugins enable <plugin-name>
cortex plugins permissions <plugin-name>
```

Keep README examples aligned with those commands.
