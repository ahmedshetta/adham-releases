# Adham releases

Signed installers for **Adham**, a calm prayer-times widget for the Windows desktop.

Download the newest `Adham-Setup-x.y.z.exe` from
[Releases](https://github.com/ahmedshetta/adham-releases/releases/latest).
Installed copies of Adham update themselves from here automatically.

## How updates are protected

Every release has a `latest.json` that says which version is newest and the SHA-256
fingerprint of its installer. That file is signed with an Ed25519 key that exists only
on the author's PC. Adham only installs an update when:

- the signature matches the public key built into Adham,
- the installer's SHA-256 matches the signed fingerprint exactly, and
- it was downloaded over HTTPS from this repository.

The source code is kept in a separate private repository; this repository holds only
the signed release files.
