# ibidemWebsite

The website for [ibidem](https://ibidem.olek.co.nz), a native git GUI.

## Automated releases & `version.txt`

The app checks for updates by fetching `version.txt` - a plain-text file
holding the latest version, nothing else (e.g. `4.1.0`). It's read from the raw
repo on GitHub's CDN:

```
https://raw.githubusercontent.com/0lekW/ibidemWebsite/master/version.txt
```

Installers are hosted on this repo's **GitHub Releases** (so `index.html` links
permanently to `/releases/latest/download/ibidem-windows-x64-setup.exe` and no
`.exe` binaries are committed to git).

When a `v*` tag is pushed to the private `ibidem` repo (or the Release workflow
is triggered manually), GitHub Actions builds the Windows installer + portable
zip, publishes them as a release here, and updates `version.txt` automatically.
