# Lab Notes — Runtime Instrumentation & System Hardening

## 1. Scope

The module studies how Android device-management utilities interact with the
runtime environment, including:

1. version-gated device checks (device codename, OS build, kernel release),
2. property-service behavior and overlay loading paths,
3. safe handling of locally staged helper artifacts.

The exercises use fictional scenarios and deliberately obfuscated *lab
specimens* to keep the teaching archive compact and to discourage students from
running sample payloads before reading the accompanying notes.

## 2. Specimen format

Every specimen in `artifacts/` uses the same container:

```
| 12-byte IV | AES-256-GCM ciphertext | 16-byte authentication tag |
```

`update.json` records, for each specimen:

- `file` — path inside the archive,
- `label` — classroom catalogue label,
- `cipher` — always `aes-256-gcm` for this term,
- `iv` / `tag` — container parameters in hex,
- `plain_sha256` — digest of the recovered specimen,
- `sha256` — digest of the encrypted file as stored.

The course lab key is distributed separately through the teaching portal and
is intentionally not committed here.

## 3. Exercise notes

### Specimen 03 — `Research.apk.enc`

A compact device-management reference package. The encrypted container was
produced from the APK built for the lab's exact-version verification exercise;
its plaintext digest in `update.json` is the reference value used when grading
the manifest checks.

### Specimen 04 — `ohh.so`

An encrypted archive of runtime overlay modules used in the loader-path
exercise. Despite the `.so` suffix chosen for the lab archive index, the file
is **not** an ELF shared object on its own — it is an encrypted bundle and is
only meaningful after the lab tooling recovers the container payload.

## 4. Version manifest

`update.json` is intentionally plain text so students can diff two archive
revisions without opening any specimen. The `version` field is checked by the
accompanying helper's update indicator.

## 5. Ethics

Only test on equipment you own or have written permission to use. All sample
names and catalogue entries are pedagogical placeholders.
