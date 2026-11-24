# Building and releasing Locus

Use [Development](development.md#setup) to install the toolchain, native libraries, and locked app dependencies. Run these commands from the repository root. The supported packaging workflow targets Debian through the official Tauri CLI.

## Versions and changelog

Record completed user-visible changes under `Unreleased` in [CHANGELOG.md](../CHANGELOG.md). Move the relevant entries into a dated version section during release preparation and leave a fresh `Unreleased` section. The website renders the same file. The release page on GitHub records published downloads.

Use [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Before 1.0, use a minor bump for substantial features or compatibility changes and a patch bump for compatible fixes. Describe any study-data migration. Prereleases use versions such as `0.2.0-alpha.1`. Keep installer versions free of build metadata.

Tauri reads the app version from the root `package.json`. To update the npm workspace and lockfile without creating a Git tag, substitute the intended version:

```bash
npm version 0.2.0 --workspaces --include-workspace-root --no-git-tag-version
```

Set the same version in [Cargo.toml](../packages/src-tauri/Cargo.toml) and run `cargo check --manifest-path packages/src-tauri/Cargo.toml` to update the Cargo package's lock entry. Review the version and changelog diff. The independent website has its own version.

## Build a Debian installer

```bash
mise run build
```

Find the DEB under `packages/src-tauri/target/release/bundle/deb/`. The installer includes the exported frontend and native app. Installed Locus uses system libraries such as WebKitGTK. For a build in the development checkout, have the developer stop the server first. An isolated checkout with its own `npm ci` can build while the original checkout is in use.

The manual [Build Debian installer workflow](../.github/workflows/debian.yml) builds the selected revision on Ubuntu 22.04, inspects the package, and uploads the DEB and `SHA256SUMS` as a 14-day workflow artifact. Check the target distribution's libraries before distributing a locally built installer.

### Application metadata

[Tauri bundle configuration](../packages/src-tauri/tauri.conf.json) defines publisher, license, descriptions, homepage, and Debian section. Cargo supplies the maintainer name. The [AppStream metadata](../packages/src-tauri/metadata/dev.hyperoot.locus.metainfo.xml) installs under `/usr/share/metainfo/` and must match the generated `Locus.desktop` entry. For metadata changes, extract the package into a fresh temporary directory and run `appstreamcli validate-tree --no-net` on that directory and `desktop-file-validate` on the extracted desktop entry.

## Install and test locally

Install with `sudo apt install ./path/to/the-generated.deb` using the actual package filename. Launch from the application launcher with the development server stopped. Check the version, open an existing PDF, test scrolling, zoom, and internal and external links, create a drawing, then reopen Locus and check that reading position and drawing contents survive.

Development and packaged builds share the application identifier and study data. Back up important data and avoid opening the same drawing for editing in both builds. `sudo apt remove locus` removes the package and preserves application data and original PDFs.

## Release decision and verification

The owner chose Debian for initial local testing and asked to use official Tauri bundling without a separate release script. The tradeoff is that other platforms and formats need their own build and install checks. An earlier DEB was built, inspected, extracted, and checked for unresolved shared libraries. The owner deferred installation testing. The workflow definition is available for future builds.

Prepare and review the version and changelog, build the exact approved revision, and test the resulting installer. After explicit release authorization, create the matching `vX.Y.Z` tag and draft GitHub Release. Attach the tested package and checksum and copy the version's changelog entry. Review before publishing.
