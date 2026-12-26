# Settings

Settings define merchant-configurable app behavior in `./settings/*.json`. The merchant edits them on the app's page in the dashboard; code reads them with `await req.swell.settings()` in functions and with the Backend client's `settings()` in a frontend; every kind of condition — function, notification, content and model event — reads them as `$settings`. Consult `swell schema setting --format=dts` for every property.

## Files, groups and fields

Each settings file is a section of the app's settings page: `label` (heading), `description` (shown under it, with Markdown links and line breaks), `fields` (content field syntax) and optional `actions` (items in the Actions menu of the app's page — see `references/actions.md`). Sections with a `position` come first, lowest first; the rest follow by label. A field's `description` is its help tooltip and its `hint` shows under it, with Markdown links; on an action field `hint` is the button's hover tooltip and `description` shows under it.

- **The group key is the filename.** Settings returned by `settings()` are namespaced under it: `settings/new-section.json` is read as `settings['new-section'].<field>`. A `_` in the name deploys as a dash, and push warns about it.
- **`field_group` does not introduce nesting** — its child fields are flattened to the parent level.
- **Select-style fields require `options` entries as `{ "value": …, "label": … }` objects** — bare strings fail validation.
- **A `default` is not a saved value.** It fills the field in the dashboard, but `settings()` and a component's `props.settings` don't have the field until the merchant saves the section. Repeat the default in the code that reads it: `settings.points?.point_value ?? 0.01`.
- **One record per app.** An app's settings files collapse to one platform record at push time. Inspect it with `swell inspect settings --app=.`. To set values for a test without the dashboard, write them to the same record: `swell api put '/settings/<app_id>' --body '{"<group>":{"<field>":"…"}}'`.
- **Saved values do not travel with the app.** An app installed in another store or environment starts with empty settings values — see `references/app-publishing.md`.

## Configuration, credentials and secrets

Two places hold credentials, by whose they are:

| | App secret | Settings field `"type": "secret"` |
| --- | --- | --- |
| Holds | The developer's credential, the same for every store: an OAuth client secret, a partner API key | One store's credential: a key the merchant enters, or a token the app obtains with OAuth (`references/oauth.md`) |
| Set by | The developer: `swell app secret set <NAME>` | The merchant in the dashboard, or the app with `PUT /settings/<app_id>` |
| Scope | Every installation and version of the app, test and live | One store environment |
| Read in a function | `req.appSecrets.<NAME>` | `(await req.swell.settings()).<group>.<field>` |

After the app's first push, run `swell app secret set <NAME>`, `swell app secret list` or `swell app secret unset <NAME>` in its directory. Needs `@swell/cli` 2.9.43 and `@swell/app-types` 1.4.1.

- **The value is typed at a hidden prompt or piped on stdin** (`printf %s "$VALUE" | swell app secret set NAME`), never passed as an argument. `list` shows names and dates, never values.
- **Names** have 1 to 64 characters of `A-Z`, `0-9` and `_`, starting with a letter. A value takes up to 4,096 bytes, and an app holds up to 32 secrets and 8,192 bytes in all.
- **`req.appSecrets` exists in deployed functions only.** It is read-only, and a name that isn't set gives `undefined`: check it before calling the provider. Workflows and frontends don't get it.
- **Under `swell app dev` it is empty** in the functions that run on the developer's machine: model events, hooks and actions. Routes and cron functions always run deployed, so they have the secrets: push a function to test a change that needs one.
- **A change reaches every installation within a minute, with no new version.** Test and live read the same secrets, so replacing one while testing replaces it in live stores too. A copy of the app with its own app record starts with none.
- **Anyone who can push the app can read its secrets**, by deploying a function that returns them. Keep the values out of logs, responses, records and settings: store staff can read those.

**Functions and managed frontends have no other runtime variables or secret bindings.** Settings configure them, and settings are not a secret store. A frontend self-hosted in the developer's Cloudflare account can use its own bindings and secrets; setup is covered in `references/frontend.md`, "Self-hosting on Cloudflare".

- The deployed function worker is uploaded with **no Cloudflare bindings** (upload metadata carries only `body_part`, `tags`, `annotations`) and the runtime wrapper discards the env argument, so `env.MY_SECRET` is undefined. `process.env` does not exist either — functions run service-worker format with no `nodejs_compat`.
- `.dev.vars` is **never uploaded** — `swell app push` ignores `**/.dev.vars*`. It feeds the `frontend/` dev server only. A managed frontend gets no custom variables or bindings either (`references/frontend.md`).
- **`"type": "secret"` masks the input; it does not protect the value.** Use it for API keys and other credentials the merchant enters, and for tokens the app obtains: the dashboard hides the value behind a show button. It is an alias of `short_text`, so the value is stored as an ordinary string and `settings()` returns it like any other field. The only access flags on a field are `public` (expose to the storefront API) and `private` (restrict from it).
- **`"readonly": true`** shows a field the merchant can't edit, such as a token the app saved. It limits only the dashboard: the app's own `PUT /settings/<app_id>` still writes it.
- Settings are **not isolated per app**. `await req.swell.settings('<other_app_id>')` is a plain `GET /settings/<id>` sent with the caller's own app credentials. An app with an empty `permissions` array — the `swell create app` default — is authorized for everything, and so is an app that declares `read_settings`. Assume any other installed app can read your provider credentials.
- Rotation of a settings value is a merchant action in App Preferences; there is no separate store to purge and no versioning of old values. A secret the merchant must not see is an app secret, or a secret binding of a self-hosted frontend. Never put it in settings or bundle it into app code. A frontend's secret binding is not available to app functions, and an app secret is not available to a frontend: code needing one runs where it is.
