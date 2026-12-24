# Clip It! — releases

Public downloads for [Clip It!](https://macbuff.com), a clipboard manager for macOS.

**The source lives in a separate private repository.** This repo exists only so
customers can download the app and so the in-app update check has something to
read — GitHub serves raw files and release assets anonymously from public repos
only, and a customer must never need a GitHub account to get an update.

## Download

Get the latest DMG from [Releases](../../releases/latest).

Requires macOS 13 or later. Universal — Apple Silicon and Intel.

## What `latest.json` is

Clip It! fetches this file about once a day and tells you when a newer version
exists. It downloads and installs that version only when you click to update.

```json
{ "version": "1.1", "url": "https://macbuff.com/download", "notes": "…" }
```

Publishing a new version:

1. `./build-dmg.sh` in the private repo (signs, notarizes and staples)
2. Upload `ClipIt.dmg` to a new GitHub Release here, tagged `v<version>`
3. Bump `version`, and write `notes` as a sentence a customer would want to read
4. Commit. The `url` above always leads to the newest release's DMG, so it never
   needs changing

Keep `version` matching `APP_VERSION` in `config.sh` exactly. If this file
claims a version that no release provides, every customer gets an update prompt
that leads nowhere.

## The two older feeds

MacStash (3.0 to 6.0.2) and Macopy (2.1 to 2.5) were shipped reading
`heyitsnab/macstash-releases` and `heyitsnab/macopy-releases`. After the
rename, GitHub redirected both names to this repository, so every old copy
read `"1.0.x"`, compared it numerically against its own `6.x` or `2.x`, and said
"You're up to date" forever.

Since 2026-09-17 those two names are repositories of their own again, each
holding only a `latest.json` (copies in `release/legacy/`) whose version is
higher than anything that app ever shipped: `6.1` for MacStash, `2.6` for
Macopy. Their `url` is `https://macbuff.com/download`, which serves the current
ClipIt.dmg. Clip It! then carries the clips, settings and license across and
quits the old app. Never lower those two numbers, and never delete
those repositories: the URLs are compiled into the old apps.

## Support

Something broken? Email the address in the app under **Settings → About**.
