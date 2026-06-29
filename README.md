# Required App Store Docs

A central repository for the legal and privacy documents required by app stores (Apple App Store, Google Play, etc.) for every app I develop. Instead of standing up a separate website for each app just to host a Privacy Policy and Terms of Service, all required documents live here and are served via raw/GitHub Pages links.

## Why this exists

App store submissions require publicly accessible URLs for documents like a Privacy Policy and Terms of Service. Maintaining a dedicated site per app is overkill. This repo keeps every app's legal docs in one place, version-controlled and easy to link.

## Structure

Each app gets its own folder containing its documents:

```
<app-name>/
  PRIVACY.md   Privacy Policy
  TERMS.md     Terms of Service
```

### Apps

- [bricky/](bricky/) — Privacy Policy and Terms of Service for Bricky

## Adding a new app

1. Create a new folder named after the app (lowercase, no spaces).
2. Add the required documents (`PRIVACY.md`, `TERMS.md`, and any others the store requires).
3. Link to the rendered files from the app store listing.

## Linking from an app store

Reference the documents by their GitHub URL, for example:

```
https://github.com/shribr/requiredappstoredocs/blob/main/<app-name>/PRIVACY.md
```

For a plain, dependency-free URL, use the raw view or enable GitHub Pages.
