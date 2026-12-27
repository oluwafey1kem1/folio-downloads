# Check that your download is genuine

Only download Folio from [this repository's releases](https://github.com/oluwafey1kem1/folio-downloads/releases).

## The checksum

Each release lists the SHA-256 of `Folio.apk`, also attached as `Folio.apk.sha256`. Work out your file's and compare. One different
character means it is not the same file.

**Windows** (PowerShell)

```powershell
Get-FileHash Folio.apk
```

**Mac**

```bash
shasum -a 256 Folio.apk
```

**Linux**

```bash
sha256sum Folio.apk
```

## The signature

Every version is signed with the same key. With the Android SDK installed:

```bash
apksigner verify --print-certs Folio.apk
```

The certificate SHA-256 must be:

```
ae63947a5cc79e6be56be50e81037712b083a55c326665d2fd35ed2a12415d34
```

Android checks this too: it refuses an update signed by anyone else.
