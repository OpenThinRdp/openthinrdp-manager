# Security policy

Please **do not** report security problems in public issues.

Write to [info@openthinrdp.com](mailto:info@openthinrdp.com), or use GitHub's private reporting when this repository
offers it (**Security** → **Report a vulnerability**). Say what an attacker can do, on which version, and how to
reproduce it. Leave out names, addresses and passwords of your own site: they are not needed.

You will get an answer as soon as possible. A fix is released as a new version, said in the
[changelog](CHANGELOG.md) and in a security advisory, crediting you if you wish.

**Supported version:** the latest release only. The manager updates itself, so staying on it takes nothing.

## Check what you downloaded

- `OpenThinRDP-Manager.exe` is signed by the project: certificate, thumbprint and how to allow it are in
  [docs/code-signing.md](docs/code-signing.md).
- Every other file is listed in `MANIFEST.txt`, signed with the release key of the project. The launcher checks it before
  every start, and does not start a manager whose files were changed.

## The devices

Problems of the thin client itself (the image, its updates, its FreeRDP) go to
[OpenThinRDP](https://github.com/OpenThinRdp/openthinrdp/security/policy). Not sure which one it is? Write to the
address above: both reach the same people.
