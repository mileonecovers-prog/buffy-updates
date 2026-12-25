# BUFFY updates

Public update feed for BUFFY, the local Windows desktop assistant.

- `latest.json` tells BUFFY which version is newest, where the installer is, its exact byte size
  and its SHA-256.
- Releases hold the installer file `BUFFY-Setup-<version>.exe`.

BUFFY reads
`https://raw.githubusercontent.com/mileonecovers-prog/buffy-updates/main/latest.json`
and installs only an installer whose size and SHA-256 match the feed. No account, key or
personal data is involved.

Only official BUFFY installers belong here. Do not edit `latest.json` without the matching
installer asset and its SHA-256.

New versions are published with the `Publish BUFFY update asset` workflow
(`.github/workflows/publish.yml`), which rebuilds the installer from staged parts, checks its
SHA-256 and size, creates the release and uploads the installer.
