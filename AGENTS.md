# OpenAmbience agent instructions

- Before deploying to `main` or publishing a release tag, compare the changes with the latest stable tag and check the [version policy](docs/versioning.md). Compatible new features require a minor version bump. Compatible fixes require a patch bump, and breaking changes require a major bump.
- Prepare the version bump before promoting a release. Keep `package.json`, the footer in `index.html`, the service worker cache key, the changelog, the release notes and the Git tag aligned. Run the release checks in the version policy.
- When the maintainer explicitly wants a branch deployment without a numbered release, state the displayed version and expected container tags before deploying. When publishing a numbered release, verify GitHub Pages, the versioned image tags and the GitHub Release.
