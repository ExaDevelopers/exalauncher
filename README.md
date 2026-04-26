# exalauncher

Public-facing repository for **ExaLauncher** — an Android home-screen launcher with a hexagonal grid of pinned apps, contacts, and web links.

This repository hosts the Privacy Policy required by the Google Play Store. The app source code lives in a separate repository.

## Privacy Policy

Live at <https://exadevelopers.github.io/exalauncher/privacy.html>.

Hosted via **GitHub Pages** from the `/docs` folder on the `main` branch.

### Setup once on the GitHub repo

1. Go to *Settings → Pages*.
2. **Source**: `Deploy from a branch` → branch `main` → folder `/docs`.
3. Wait a couple of minutes; the URL above starts resolving.

### Editing the policy

Edit `docs/privacy.html`, commit, push. GitHub Pages picks up the change within ~1 minute.

The policy still has three placeholders that the publisher (Paolo Torggler) must fill in before going live:

- Full legal name
- Residence address (optional but recommended for GDPR data-controller field)
- Italian tax code (codice fiscale)

The contact email is already set to `devteam@bitforfun.com`.

## Why a separate repo

Decoupling the public Play Store assets (privacy policy, eventual store-listing landing page, support contact) from the source code lets the source repository stay private while the Play-required URL stays publicly reachable for the lifetime of the app.
