By default the CI `build-test` action in GHA creates _pre-release_ versions of the libpalaso nuget packages.

Official product releases should be based on a _release_ version of the libraries. When a product team is preparing to release a new version of their product, they can create a new release of libpalaso following these steps:
1. * Ideally, post something in the `commonlibraries` channelon Slack to give others a chance to finish off pending work that should be included in the release.
1. * Add the new version number to `CHANGELOG.md`. Verify that all relevant changes are mentioned in the changelog.
1. * Create a git tag with the new version, e.g. `v8.0.0`.
1. * Manually run the `build-test` action in GHA, which will create the nuget packages and publish them on nuget.org.

## Optional

* Create a **release on GitHub** based on the git tag. Paste the text with the changes since the last release from `CHANGELOG.md` as
  release notes.
* **Delete** (hide) the now obsolete **pre-release versions** on nuget.org (e.g. once version X.0.0 is released we should hide the pre-release version X.0.0-pre-whatever to remove clutter). [SIL.NuGetCleaner](https://github.com/sillsdev/SIL.NuGetCleaner) can be used to do that.