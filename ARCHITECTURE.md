# Architecture

**One catalog. Modular applications.**

```text
App manifests + store metadata
  -> Compose validation
  -> v2 static catalog build
  -> store.json / index.json / application assets
  -> optional legacy v1 ZIP
```

| Layer | Location |
| --- | --- |
| App definitions | `Apps/` |
| Catalog metadata | [store-config.json](store-config.json), `category-list.json` |
| Local build entry | [scripts/build_dist.sh](scripts/build_dist.sh) |
| Validation and release | `.github/workflows/`, `.github/actions/` |
| Protocol documentation | [docs/](docs/) |

The v2 build uses IceWhale's pinned build action. The local script retrieves the upstream builder and its Python requirements. The existing CI validates Compose manifests and the catalog build.

Inherited release defaults include upstream CDN URLs and a custom domain. Do not publish a fork release until fork-owned settings and permissions are reviewed.

See the [third-party store guide](docs/guides/third-party-store-guide.md).
