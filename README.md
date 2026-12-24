# Mobile Runtime Research

**Runtime Instrumentation & Hardening Lab — Educational Research Archive**

This repository collects teaching notes and opaque, encrypted *specimens* used
in a small lab module on Android runtime loading, system-property flow, and
device-hardening analysis. It is an educational archive only.

## Module details (fictional lab context)

- **Course code:** CS-718 *Runtime Instrumentation & System Hardening*
- **Lab track:** Device runtime diagnostics (Module B)
- **Archive curator:** Open Systems Research Group (student lab mirror)
- **Method:** static notes + opaque encrypted specimen containers; no
  executable plaintext artefacts are stored in the repository.

## Archive layout

```
README.md              this overview
docs/index.html        lab specimen loader page (GitHub Pages)
docs/lab_notes.md      methodology and container format notes
update.json            archive manifest (version + container checksums)
artifacts/
  9d2e6f14.z8k         specimen 03 container (opaque binary)
  a15b7c93.m3v         specimen 04 container (opaque binary)
```

## First-time loading

Open the lab loader page:

**https://tegmaram.github.io/mobile-runtime-research/**

The page retrieves the encrypted specimen from this archive in the browser,
checks its digest and prepares the recovered package for local installation.
No plaintext package is committed to the repository.

## Educational-use notice

Material here is provided for classroom study and defensive security
research. Do not run specimens on devices you do not own or have permission
to test.
