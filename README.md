# YouTube Title Font (Firefox)

A tiny Firefox extension that changes the watch-page video title font from:

```css
font-family: "YouTube Marquee", Roboto, sans-serif;
```

to:

```css
font-family: Roboto, sans-serif;
```

It does this with one CSS rule. There is no popup, options page, background script, JavaScript, or requested permission.

## Install

1. Download the signed `.xpi` file from the project's GitHub Releases.
2. Open Firefox and visit `about:addons`.
3. Drag the `.xpi` file into the Firefox window (or use the gear menu → Install Add-on From File).
4. Confirm installation.

## Automatic GitHub Releases

The workflow in `.github/workflows/release.yml` runs when you push a tag matching `v*`. It signs the add-on through Mozilla Add-ons (AMO), then attaches the signed `.xpi` to a GitHub Release.

### One-time setup

1. Create an unlisted add-on submission on [addons.mozilla.org](https://addons.mozilla.org/developers/).
   - You only need to submit the extension once to obtain its add-on identity and signing credentials.
   - Keep the add-on ID in `manifest.json` (`browser_specific_settings.gecko.id`) consistent with the submitted add-on.
2. Create AMO API credentials in your AMO developer account.
3. In the GitHub repository, open **Settings → Secrets and variables → Actions** and add:
   - `AMO_JWT_ISSUER` — AMO API key (JWT issuer).
   - `AMO_JWT_SECRET` — AMO API secret.
4. Push a version tag, for example:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

The workflow creates a GitHub Release containing the Mozilla-signed `.xpi`. Firefox's normal release builds require signed add-ons; simply renaming a ZIP to `.xpi` is not sufficient.

## Local development / temporary install

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select this project's `manifest.json`.

Temporary add-ons are removed when Firefox restarts.

## Scope

The rule targets the watch-page title selector supplied in the request:

```css
ytd-watch-metadata[title-headline-xs] h1.ytd-watch-metadata
```

It intentionally does not change thumbnails, recommendation titles, descriptions, comments, or other YouTube text.
