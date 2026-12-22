# Releasing typed-css-imports

Releases are published only from CI ([`release.yml`](.github/workflows/release.yml)); `prepublishOnly` refuses a local publish.

1. Bump `version` in package.json and add a matching `## <version>` section to CHANGELOG.md. Merge it to `main` through a pull request.
2. Push a signed, annotated tag: `git tag -s v<version> -m v<version> && git push origin v<version>`.
3. The workflow checks that the tag is on main, that the commit and tag are signed, and that the version matches package.json and CHANGELOG.md, then runs the tests and the packed-package check and stages the version on npm through trusted publishing. A prerelease version (`1.2.0-beta.0`) goes to the `beta` dist-tag.
4. Approve the staged version with 2FA (`npm stage approve <id>`, or on npmjs.com). Until then it isn't installable. The GitHub release, with the CHANGELOG.md section as notes and a CycloneDX SBOM, is created after staging.

Releases are immutable: once published, the tag and its files cannot change. Fix a
bad release with a new patch version.
