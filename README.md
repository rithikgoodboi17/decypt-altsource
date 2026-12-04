# Decypt AltSource

A curated AltSource feed for LiveContainer and compatible AltStore-based installers.

## Source URL

`https://raw.githubusercontent.com/rithikgoodboi17/decypt-altsource/main/source.json`

## Apps currently included

| App | Version | Official source |
|---|---|---|
| iSH | Build 813 (pre-release) | [iSH project](https://ish.app/) · [official IPA](https://github.com/ish-app/ish/releases/download/builds/813/iSH.ipa) |
| UTM | 5.0.9 | [UTM project](https://getutm.app/) · [official IPA](https://github.com/utmapp/UTM/releases/download/v5.0.9-2/UTM.ipa) |

The feed points directly to developer-hosted IPA files. This repository does not upload, repackage, or mirror the binaries.

## Curation policy

This repository does not mirror decrypted or commercial IPA files from third-party catalogues.

Apps are added to the installable feed only when:
- the app is open-source or its developer/rightsholder provides an official distribution source;
- the IPA comes from a traceable upstream release or official developer feed;
- the bundle identifier, version, download URL and app metadata can be checked.

For apps that do not meet those conditions, this repository may list the official project or developer download page as an external reference, but will not host or repackage the IPA.

## Updating the feed

1. Check the upstream project's official repository or developer website.
2. Verify its licence and redistribution terms.
3. Verify that the release asset is an IPA and that its metadata matches the project.
4. Add the app entry to `source.json` and validate the JSON before committing.

## Safety note

A valid IPA, a successful download, or a listing on a third-party site does not prove that an app is safe. Review the upstream source, permissions, signing identity where available, and release history before installing. Nightly and pre-release builds may contain bugs.
