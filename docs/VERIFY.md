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

With the Android SDK installed:

```bash
apksigner verify --print-certs Folio.apk
```

It lists two certificates. The SHA-256 for Android 13 and newer must be:

```
db253f2c2ba5c364a2fddb578257116446f76a488420708568ca88cf540dcc32
```

and for older versions of Android:

```
e5dbde4bdae7d116c31454dc4f897ba874eeb78631d321103304d847a621d863
```

Android checks this too: it refuses an update signed by anyone else.
