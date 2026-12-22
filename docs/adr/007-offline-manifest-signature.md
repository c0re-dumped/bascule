# 7. Update manifests are signed offline, over their exact bytes

- Status: accepted
- Date: 2026-12-22
- Author: Arlen
- Issues: #19, #40, #41, #59, #63

## Context

A device must only install firmware that the organization really published. Before it downloads
anything, it receives a manifest that describes the release: version, target board, size and SHA-256
of the binary. If the manifest can be trusted, checking the SHA-256 is enough to trust the binary too.

The question is who signs the manifest, and where the private key lives. Whoever holds that key
decides what every device installs. The server is the most exposed part of the system, because anyone
can reach it from the internet.

## Decision

1. **Manifests are signed offline.** The person who publishes a release runs `fo-sign` on their own
   machine. It hashes the binary, writes the manifest and signs it. The private key of the `stable`
   channel is never on the server or in the CI. The `dev` and `beta` channels use a separate test key,
   which the CI may hold.
2. **The signature covers the exact bytes of the manifest.** The server stores and sends these bytes
   unchanged, in base64, next to the signature. The device checks the signature first, and only then
   reads the JSON.
3. **The algorithm is ECDSA P-256 with SHA-256**, so that the project keeps a single type of key. The
   signature is 64 raw bytes: r, then s.
4. **The server checks signatures but cannot create them.** When a release is uploaded, it checks the
   signature, then that the size and SHA-256 in the manifest are those of the binary.
5. **The public keys are compiled into the firmware**, each with its `key_id` and the channels it can
   sign for.
6. **A key is replaced through a release.** A firmware signed with the current key also contains the
   next one. Once every device runs it, releases are signed with the new key, and a later firmware
   drops the old one.

## Alternatives

| Alternative | Why not |
| --- | --- |
| The server signs the manifest | The private key would be on the most exposed machine. Taking over the server would be enough to install any firmware on every device. |
| The server writes the manifest, a person signs it | They would sign a SHA-256 calculated by the server, with no proof that it belongs to the binary they built. |
| Ed25519 | The secure boot of the ESP32-C6 accepts ECDSA P-256 but not Ed25519, so the project would need two types of key. |
| JWT, COSE or canonical JSON | The device would need a larger parser, and would run it before the signature is checked. |
| Public key received at enrollment | The device would trust any key the server gives it, so a compromised server could give its own. |
| Public key written in eFuse | An eFuse cannot be rewritten, so a key could not be replaced. |

## Consequences

- An attacker who controls the server can only offer releases that are already signed. `sequence`,
  `secure_version` and `expires_at` limit this further: a device refuses an old release even when its
  signature is valid (#59).
- Publishing on `stable` needs the person who holds the key. It cannot be fully automated.
- The `stable` key is the most sensitive secret of the project. It is never committed, and it needs a
  backup: without it, nobody can publish a `stable` release any more.
- If that key leaks, point 6 is the remedy, but a device trusts the leaked key until it is updated.
- `POST /api/v1/releases` receives the manifest and its signature with the binary, instead of a
  signature of the binary alone (#63).
