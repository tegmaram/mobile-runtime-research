# Mobile Runtime Research

**Runtime Instrumentation & Hardening Lab — Educational Research Archive**

This repository collects lab notes and encrypted specimen archives used in an
educational research module on Android runtime loading, system-property flow,
and device-hardening analysis. It is maintained as a small teaching archive for
reproducible coursework and peer review; it is not a production distribution
of any application.

## Module details (fictional lab context)

- **Course code:** CS-718 *Runtime Instrumentation & System Hardening*
- **Lab track:** Device runtime diagnostics (Module B)
- **Archive curator:** Open Systems Research Group (student lab mirror)
- **Method:** static notes + encrypted lab specimens; specimens are never
  distributed in executable plaintext inside the archive.

## Archive layout

```
README.md              this overview
docs/lab_notes.md      lab methodology and specimen format notes
update.json           archive manifest (versions + specimen checksums)
artifacts/
  Research.apk.enc     Lab specimen 03 — encrypted device-management package
  ohh.so               Lab specimen 04 — encrypted runtime-module bundle
```

## Specimen use

The `artifacts/` files are opaque AES-256-GCM containers. Their initialization
vectors, authentication tags, plaintext hashes and sizes are recorded in
`update.json`. They are retained only as encrypted reference samples for the
lab exercises described in `docs/lab_notes.md`.

## Educational-use notice

All material here is provided for classroom study and defensive security
research. Do not run lab specimens on devices you do not own or lack explicit
authorization to test.
