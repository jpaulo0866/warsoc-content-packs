# WarSOC content packs

The default content packs of [WarSOC](https://github.com/jpaulo0866/warsoc-demo): dashboards,
navigation, detection rules, alert feeds, data formats, data models, Data Studio pipeline
templates, knowledge-base articles and the rest of the product content an installation runs on.

WarSOC installs these packs from the **GitHub Releases** of this repository. Default packs are
read-only in WarSOC; a customer who wants to change one customizes (clones) it and later merges
new default versions into their copy.

## Layout

```
packs/<pack-id>/
  pack.yaml                          manifest: id, name, version, publisher, category,
                                     description, minProductVersion, dependencies
  objects/<Kind>/<object-id>.json    typed objects: {"kind", "id", "name", "spec"}
  dashboards/<dash-id>/config.json   dashboard definition (layout, widgets, navigation)
  dashboards/<dash-id>/queries.json  widget queries in WarSOC SQL ("dialect": "warsql/1")
  kb/<NN-Title>.md                   knowledge-base articles (served as warsoc/<NN-Title>.md)
```

Object kinds a pack can carry:

| What | Kind |
|---|---|
| Data format of a source (parse step, field descriptions, table mappings) | `SourceSchema` |
| Data model (canonical raw, silver and gold tables) | `TableSpec` |
| Normalization and parsing to silver and gold tables | `PipelineTemplate` |
| Dashboards | `dashboards/<id>/` |
| Detection rules | `Detection` |
| Alerts (feeds into the Detections Queue) | `AlertFeed`, `AlertTemplate` |
| Navigation, toggles, reading guides, MITRE mappings, integrations, … | `NavigationEntry`, `ToggleDefault`, `ReadingGuide`, `MitreMapping`, `Integration`, … |

The full list is `KnownKinds` in WarSOC's `internal/contentpacks/pack.go`.

## Changing a pack

1. Edit the pack and **bump its `version`** in `pack.yaml` (semantic versioning). A pack whose
   content changed at the same version fails validation and the release.
2. Validate from a WarSOC checkout (`backend/`):

   ```bash
   go run ./src/golang/cmd/contentpack validate -src ../../warsoc-content-packs/packs
   ```

3. Try it in a local WarSOC: `./warsoc.sh start` in a sibling `warsoc-demo` checkout loads packs from
   `../warsoc-content-packs/packs` (`CONTENT_PACKS_DIR`), unsigned, without a release.
4. Open a pull request. The `validate` workflow builds every pack and checks version bumps against
   the latest release.

Generated content (CSPM and Endpoint Security dashboards, integrations, Data Studio templates,
sample-based source schemas) is written here by the generators in `warsoc-demo/backend/scripts/`,
which find this repository through `WARSOC_CONTENT_REPO` (default `../warsoc-content-packs`).

## Releases

A push to `main` that changes `packs/**` runs the `release` workflow. It validates, builds every
pack, signs each archive with the WarSOC release key and publishes a release tagged
`content-YYYY.MM.DD.N` with:

- `<pack-id>-<version>.warsocpack`: one signed archive per pack (every pack, changed or not);
- `catalog.json`: the release tag and, per pack, `id`, `version`, `digest`, `sha256`, `file`,
  `minProductVersion` and `dependencies`, in dependency order.

No release is published when no pack's content changed.

WarSOC reads `https://github.com/jpaulo0866/warsoc-content-packs/releases/latest/download/catalog.json`
(`CONTENT_PACKS_REGISTRY_URL`) and accepts only archives signed by its compiled-in release keys. It
also embeds a snapshot of a pinned release for first boot and offline installs; `warsoc-demo`
updates that snapshot with `python3 backend/scripts/content_packs.py pin <tag>`.

Repository secrets the workflows need:

| Secret | Value |
|---|---|
| `CONTENT_PACK_RELEASE_KEY` | The WarSOC release private key, `ed25519-seed:<base64>` (ADR-0082): release key 2 (key id `f1bef5b2a91bb5e8`), whose public key every WarSOC BFF since 2026-12-15 trusts. A new key must be added to `releasePublicKeys` in warsoc-demo before it signs a release. |
| `WARSOC_DEMO_DEPLOY_KEY` | The private half of a read-only deploy key on `jpaulo0866/warsoc-demo` (which holds the validator); the workflows check that repository out over SSH with it. |
