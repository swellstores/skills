# Publishing & Distribution

`swell app push` deploys working state to the developing store's test environment. Distribution is a separate lifecycle built on immutable **versions**: create a version, install it into store environments, and optionally release it for App Store publication. All commands operate on the app in the current `swell.json`.

## Creating versions — `swell app version`

```bash
swell app version                      # print the latest remote version
swell app version 1.0.0 -m "First release" -y
swell app version patch -y             # semver release types: major|minor|patch|pre*
```

- A version snapshots the app's current state: before creating it, the command pushes all app configs and deploys the frontend, then registers the version remotely and writes it back to `swell.json`.
- The first version requires an explicit argument — with no remote version yet, the no-argument form only reports status. (Once versions exist, the no-argument form proceeds to create one only when `swell.json`'s version is already ahead of the remote.) Each new version must be semver-greater than the current one; equal or lower versions are rejected.
- Prompts for a change description and a confirmation unless `-m` / `-y` are passed.
- Git integration: commits the `swell.json` version change and tags `<version>` (`--no-git-tag` to skip the tag). In a non-git directory the remote version is still created before the git step fails — treat the trailing `fatal: not a git repository` as cosmetic and do not re-run (the re-run fails because the version now exists).
- `--amend` updates the description of an existing version instead of creating one.

## Installing — `swell app install`

```bash
swell app install -v 1.0.0 -s other-store-id -e live
```

- Installs a version (default: latest) into a store environment (default: live). Store and environment are prompted interactively when omitted; there is no `-y`, so pass `-s` and `-e` explicitly.
- `-s` and `-e` skip the install confirmation. Once the store and environment are known, the command checks that no other app holds the app's ID there, and stops with `[APP_ID_IN_USE]` and nothing installed if one does (see "One app per ID in a store environment"). It installs the app the current store owns, never another owner's app with the same ID.
- The developing store's own test environment is not a valid target — that is where the source app already lives. Installing into the developing store's live environment, or any environment of another logged-in store, is the supported path.
- An installed app gets its own API keys per store environment and starts with **empty settings values** — defaults from `./settings/` files do not carry over as saved values. Configure the app's settings in the target store after installing.

## Updating and uninstalling

Installing a newer version over an existing install is **not a patch — it is a full uninstall followed by a reinstall** of every config. `swell app install` against a store that already has the app PUTs the new `version` to `/client/apps/<app_id>`, which triggers that update. Theme apps are the exception: they reinstall in place without the uninstall pass.

Uninstall removes installed *resources*, by config type:

| Config type | What uninstall does |
|---|---|
| `model` (app's own collection) | deletes the collection definition |
| `model` (standard-model extension) | `$unset __app.<app_id>` — the extension fields leave the standard model's schema |
| `content` | deletes the content record |
| `notification` | deletes it, or blanks `content.html` when another config shares the name |
| `setting` | deletes the app's settings **config** record (fields, defaults, labels, actions) |
| `webhook`, `function` | deletes the record |
| `file`, `asset`, `theme`, `frontend` | untouched — installed as files only |

**Record data and saved settings are kept unless the uninstall clears them.** Rows in the app's own collections, `$app.<app_id>.*` values already written onto standard records and the saved settings values all survive, and become addressable again once the app is reinstalled. An uninstall can clear them, from the CLI or the dashboard's uninstall dialog: `--clear-settings` ("Clear app settings") deletes the saved settings, and `--clear-data` ("Clear app data", store owner only, can't be undone) deletes the app's records and the fields it added to standard records. Never treat an uninstall without them — or the uninstall half of a version update — as a data reset; plan migrations on that basis.

Uninstall is a **reversible flag, not a delete**: it sets `uninstalled: true` on the installed app, and reinstalling flips the flag back and restores the app's `public_id`. While `uninstalled` — or `active: false` — the installed app's credentials stop authenticating, surfacing as `app_uninstalled` / `app_inactive`.

```bash
swell app uninstall <app record id> -s <store> -e <environment> --yes
```

- **The argument is the app's record id** (24 hexadecimal characters), as a refused push or install prints it, not the `id` in `swell.json`. The command needs no app folder. `-s` defaults to the current store and `-e` to `test`; without a terminal it needs `--yes`. From `@swell/cli` 2.9.45; `swell app _uninstall`, its earlier name, still works.
- **It refuses a development install**: delete the store's own app with `swell app delete`, run from its folder, and uninstall the store's own theme in the dashboard. It also refuses an app or theme that storefronts use: delete those storefronts first.

Two guards to expect rather than retry through: a theme app with connected storefronts refuses to uninstall (`Cannot uninstall theme app with connected storefronts`), and any install, update, or uninstall attempted while another async app operation is in flight fails with `App is currently processing '<type>'`.

## One app per ID in a store environment

Two different apps can't be installed with the same ID in one store environment; two themes can. A disabled app still holds its ID, and only uninstalling frees it. `swell app push` and `swell app install` check this before they upload or install anything, and stop with exit code 1 (`@swell/cli` 2.9.45 or later):

```
Error: [APP_ID_IN_USE] "Acme Reviews" (1.2.0) already uses app ID "reviews" in Test. Uninstall it to free the ID.
```

**Follow what the refusal prints**: it names the exact command or dashboard page for each app that holds the ID. The ways out:

- **Uninstall the holder**: `swell app uninstall` with its record id, or `swell app delete` from its folder for a development app. Its settings and data stay in the store, and your app doesn't get them.
- **Keep both apps**: choose an unused `id` in `swell.json` and push again.
- **Replace the holder and take over its settings and data**: `--replace-app`, below.

## Replacing an installed app — `--replace-app`

When the holder is an installed version of another app with the same `id`, typically an App Store app whose source you changed, the store's owner can replace it with the app in the folder and keep the merchant's settings and data. A store's data is kept under the app's record id, so a plain push or install of your app starts empty; the flag moves it.

```bash
swell app push --replace-app --yes                                        # test
swell app install --replace-app -s <store> -e live -v <version> --yes     # live, in the store that owns the app
```

The command prints a plan and asks once; without a terminal it needs `--yes`. It then uninstalls the original, moves the data, and pushes every file or installs the version.

- **Moves:** the records of the original's collections, its fields on standard records and its saved settings, as they are. A renamed or retyped field needs your own migration.
- **Doesn't move:** app secrets, the merchant's edits to notifications, past events and logs.
- **Shipping, payment and tax services** the original served are switched off, and stay off until the merchant selects your app's in Settings. The app is absent from that environment until the command ends.
- **If it stops, run the command it prints to resume.** The store records how far it got.
- **It is refused, before anything changes,** when the user isn't the store's owner, when the holder is a development app, a theme or a storefront app, when storefronts use the original, and when your app already has data there.

## Releasing — `swell app release`

```bash
swell app release 2.0.0 --release-notes ./releases/v2.0.0.md
swell app release 2.0.0 --amend -m "Corrected description"
```

Marks a version as released for App Store publication. Released versions are reviewed by the Swell team before they are published, and the app must be connected to a partner account with publishing access — private distribution via `swell app install` needs neither.

- If the version does not exist yet, it is created first (same flow as `swell app version`).
- Re-releasing an already-released version errors; use `--amend` to update its description or release notes.
- `--release-notes <file>` attaches release notes from a file; `--not-supported` marks the version as not officially supported by the developer.
- One version can be staged at a time — releasing a different version unstages the currently staged one (confirmed interactively; `-y` covers it).

## Price

An app's price is set in the partner dashboard, not in `swell.json`: open the app and choose **Edit price**. A change applies at once, with no release or review, and is logged in the app's price history. `swell.json` price fields (`price`, `price_interval`, `price_trial_days`, `price_external`) are ignored; `swell app push` warns about them and drops them, so remove them.

| Setting | Values | Notes |
|------|------|------|
| Free, Paid or Paid to the provider | | Paid to the provider (`price_external`) means the provider bills the merchant; Swell bills nothing |
| Amount (`price`) | USD | Themes $100 to $500 one-time; other apps $5 to $1,000 monthly or $5 to $5,000 one-time |
| Billing (`price_interval`) | Monthly or One-time | Themes are one-time. A paid app with installs can't switch between the two |
| Free trial (`price_trial_days`) | 0 to 30 days | Not for themes |

Companion apps are always free. A price can't change while a sale is scheduled or running. When a monthly price goes up (or a free app becomes paid monthly), stores that already have the app keep the old price for 30 days and are emailed; new installs pay the new price at once. A one-time app's existing installs pay the price they installed at, or nothing if they installed it while it was free.

## Listing

The App Store listing is the app record, filled from the app's files whenever a push changes them:

| Source | Fields |
|---|---|
| `swell.json` | `name`, `description` (≤ 70 chars), `support_email`, `support_url`, `documentation_url`, `demo_url`, `repository_url`, `preview_video_url`, `images`, `highlights`, the billing fields; for storefronts and themes also `use_cases`, `purchase_options`, `features` |
| `DESCRIPTION.md` at the app root | `full_description`, as Markdown without HTML, up to 20,000 characters |
| image files | the icon, preview images, and the images of `images` and `highlights` |

- **The files are the listing.** A key removed from `swell.json` clears its field, and deleting `DESCRIPTION.md` clears the full description. Price fields are ignored (see "Price"). A `full_description` in `swell.json` is not applied, and push warns about it.
- **Images bind by path, when the image file is pushed.**
  - The icon is `assets/icon.*`, or the file `logo_src` names. Draw it with **square corners**: the surfaces that display it round it themselves.
  - The preview images of a storefront or theme are `assets/preview.*` and `assets/preview-mobile.*`, or the files `preview_src` and `preview_mobile_src` name.
  - Each `images` entry (`id`, `image_src`, optional `title` ≤ 40 and `description` ≤ 140 chars) and each `highlights` entry (`id`, `title` ≤ 40, `description` ≤ 140, optional `image_src`) shows the file at its `image_src`.

  Each path names a file in `assets/` by its path from the app root (`assets/logo.png`); push warns when it does not, or when the app has no such file. A path pointed at a file that is already pushed and unchanged binds nothing until the file is pushed again: `swell app push --force`. Deleting or renaming a bound file leaves its image on the listing; to change an image, replace the file under the name it is bound by.
- **Release checks that the listing is complete**; push checks only the values it is given. Every app needs `name` and `description`; every app but a theme needs the icon and at least one bound `images` entry; a `storefront` of kind `shop` whose theme provider is not `app` also needs `assets/preview.*`. Only storefronts and themes may have preview images, `use_cases`, `purchase_options` or `features`. A failure lists what is missing, as in `App must have the following to release: name and description in swell.json; assets/icon.* and at least one image described in the images section in swell.json.` Staging and publishing check only that the version is released.

`./assets/` is the app's only **public** directory: asset files are stored non-private and served from an unauthenticated CDN URL, while every other file `swell app push` uploads (functions, models, settings, `package.json`, tests) is stored private with no URL. Put nothing in `assets/` you would not publish.
