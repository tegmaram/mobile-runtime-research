# Lab Notes — Runtime Instrumentation & System Hardening

## 1. Scope

The module studies how Android device-management utilities interact with the
runtime environment: exact version checks (device codename, OS build, kernel
release), property-service behaviour, overlay loading paths, and safe handling
of locally staged helper artefacts.

## 2. Specimen container format

Every specimen under `artifacts/` uses the same opaque container:

```
| 12-byte nonce | AES-256-GCM ciphertext | 16-byte authentication tag |
```

`update.json` records for each container: `file`, `role`, `cipher`, `iv`,
`tag`, `sha256` (container digest), `plain_sha256` (recovered specimen digest)
and `bytes`. The lab key is distributed separately through the teaching portal
and is not committed here.

## 3. Specimen index

- **Specimen 03 — `d8e3a1f7.w5m`** — device-management reference package used
  in the exact-version verification exercise.
- **Specimen 04 — `a9c4b620.k3v`** — runtime-module bundle used in the loader
  path exercise. It is not an ELF object despite being indexed as a module
  specimen; it is a compressed, encrypted bundle.

## 4. Version manifest

`update.json` is plain text so two archive revisions can be diffed without
opening a specimen. The `version` and `versionCode` fields drive the update
indicator in the accompanying helper.

## 5. Ethics

Only test on equipment you own or have written permission to use. All names
and catalogue entries are pedagogical placeholders.
