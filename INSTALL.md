# Nexus Hub — Installation and testing

**A catalog fork, not a CasaOS replacement operating system.**

1. Install compatible CasaOS or ZimaOS via its official instructions on authorized hardware.
2. Clone the catalog source. Review application definitions, image tags, platform support, volumes, ports and requested privileges.
3. Follow the [third-party store guide](docs/guides/third-party-store-guide.md). Build the catalog using the documented `./scripts/build_dist.sh` path or verified upstream build action.
4. Validate the output using the original repository's workflow. Test with a separate local catalog/test instance; do not overwrite existing app data.
5. Add only a verified, maintainer-approved catalog URL using the client-specific third-party store guide. No independent Nexus Hub published catalog URL is claimed here.
6. Test app installation, update, uninstall and rollback with disposable data; only then approve a main catalog.

[Release policy](RELEASE-POLICY.md)
