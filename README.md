# Decypt AltSource

A curated AltSource feed for LiveContainer and compatible AltStore-based installers.

## Source URL

`https://raw.githubusercontent.com/rithikgoodboi17/decypt-altsource/main/source.json`

## Curation policy

This repository does not mirror decrypted or commercial IPA files from third-party catalogues.

Apps are added to the installable feed only when:
- the app is open-source or its developer/rightsholder permits redistribution;
- the IPA comes from a traceable, reputable upstream release;
- the bundle identifier, version, download URL and app metadata can be checked.

For apps that do not meet those conditions, this repository may list the official project or developer download page as an external reference, but will not host or repackage the IPA.

## Updating the feed

1. Check the upstream project's official repository or developer website.
2. Verify its licence and redistribution terms.
3. Verify that the release asset is an IPA and that its metadata matches the project.
4. Add the app entry to `source.json` and validate the JSON before committing.

## Current status

The feed is initialized and currently contains no app entries. Apps will be added after their source and redistribution permissions have been checked.

## Safety note

A valid IPA, a successful download, or a listing on a third-party site does not prove that an app is safe. Review the upstream source, permissions, signing identity where available, and release history before installing.
