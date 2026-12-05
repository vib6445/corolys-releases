# Corolys releases

Signed update packages for the Corolys desktop app (macOS).

The app reads `latest.json` from the newest published release and installs a package only if its signature matches the public key built into the app. This repository holds release assets only; it contains no source code.

Each release contains:

- `Corolys_<version>_<arch>.app.tar.gz` – the app as an update package
- `Corolys_<version>_<arch>.app.tar.gz.sig` – its signature
- `latest.json` – the update feed the app reads
- `SHA256SUMS` – checksums of the files above
