# Integration Apps

Read before authoring or debugging any extension. Then load the reference of the extension's type — `payment-extensions.md` (for `payment`), `shipping-extensions.md` (for `shipping`), `tax-extensions.md` (for `tax`) or `discount-extensions.md` (for `discount`) — not the others. Settings, functions, and assets behave like any other Swell app; the only architectural difference is that extension slots let native platform flows dispatch into app-provided behavior. Files the store's domains serve at `/.well-known/`, which any app can ship, are under ".well-known files" below.

## Binding Model

`swell app push` deploys code; it does not activate it. Dispatch fires only when (a) a native settings record selects this app via `extension_app_id`/`extension_config_id`, AND (b) the handler's `config.extension` matches the manifest extension `id`. Most "function never runs" reports are merchant-activation gaps, not code bugs.

The extension `id` is the stable join key — `swell.json` extension `id`, function `config.extension` (a string), component `config.extension.id` (an object, see `payment-extensions.md`), and platform `extension_config_id` must all match exactly. A payment extension also has a method id, `method` else `id`, which names its store payment method and its billing details (`payment-extensions.md`, "Manifest").

`swell inspect extensions [--app=.]` returns three structured routing fields. Branch on `action_owner` first:

- `action_owner` — `dev` (resolve `action`), `merchant` (surface `action` verbatim, stop debugging), or `null` (no action when activated).
- `action` — pre-formatted next-step string. Use as-is; do not paraphrase.
- `status` — labeled outcome (`activated`, `gateway missing`, `no handler`, `settings unavailable`, etc.). Match the literal string, not a paraphrase. Diagnostic only — let `action_owner`/`action` drive behavior. Use `@swell/cli` 2.9.57 or later: older ones look an alternative method up under its extension `id` instead of its method id, and those before 2.9.33 report a card gateway as activated while the card method dispatches to another app.

Detail mode (`swell inspect extensions app.<slug>.<extId>`) adds a `Next steps:` footer of runnable commands; merchant-UI steps are prefixed `(merchant)`.

Non-obvious invariants:

- **`enabled` means what it means on the native settings record.** A shipping carrier with `enabled: false` is not rated, and a discount app's entry with `enabled: false` is not asked; a payment method with `enabled: false` is not listed in checkout and still dispatches for a payment made with it. Tax settings have no `enabled`.
- **`missing_required_events` is independent of `status`.** Partial event coverage still reports `activated` — check the field separately.
- **Use `app.<slug>.<extId>` from list-mode column 1** as the extension identifier. Hex ids from `bound.functions[].id` / `bound.components[].id` are not accepted — extensions are a synthesized resource with no canonical 24-char id.
- **Non-null `local_diff`** means the deployed manifest differs from local `swell.json` — `swell app push` before debugging dispatch.

## Manifest

Scaffold with the CLI:

```bash
swell create app my_payment --type integration --integration-type payment --integration-id my-method -y
```

Manifest for an extension whose functions read only their own settings, which needs no scope. `permissions` lists the scopes of the implementation's other Backend operations (`references/permissions.md`); with none, the array stays empty and grants full access, the limitation `references/permissions.md` explains:

```json
{
  "id": "my_payment", "name": "My Payment", "type": "integration", "version": "1.0.0",
  "permissions": [],
  "extensions": [{ "id": "my-method", "type": "payment" }]
}
```

Extension config ids use hyphens by convention (`my-method`). Because a payment extension's method id doubles as an object key in billing payloads, a hyphenated id must be quoted in JS — `billing["my-method"]`, not `billing.my-method`.

Each extension entry binds into one native flow:

| Type | Native flow | Resources |
|------|-------------|-----------|
| `payment` | payment method, gateway, intent, charge, refund | `settings/`, `functions/`, optional `components/` |
| `shipping` | shipment rating | `settings/`, `functions/`, optional `components/` |
| `tax` | tax calculation | `settings/`, `functions/` |
| `discount` | discounts and codes added after promotions and coupons | `settings/`, `functions/` |

Extension fields:

| Field | Required | Applies | Notes |
|------|------|------|------|
| `id` | yes | all | Stable extension config id; unique within the app |
| `type` | yes | all | `payment` \| `shipping` \| `tax` \| `discount` |
| `name`, `description` | no | all | Admin display; fall back to the app's |
| `setting` | no | all | Settings-config **name** (not filename) to render. See Settings for the full resolution order |
| `method` | no | payment | The method id, falling back to `id` (platform formula `if(method, method, id)`): `card` makes the app the card gateway, any other id is the app's own method. `payment-extensions.md`, "Manifest" |
| `method_icon_src`, `gateway_icon_src`, `gateway_logo_src` | no | payment | Images the dashboard shows for the extension; see below |
| `carrier_icon_src` | no | shipping | The same, for a shipping extension |
| `product_tax_code` | no | tax | `{ label?, reference_url? }`: the app reads products' `tax_code`, so the dashboard shows the product Tax code field. `tax-extensions.md`, "Product tax codes" |

An extension's `method_icon_src`, `gateway_icon_src` or `carrier_icon_src` names an image in `assets/` by its path from the app root, and the dashboard shows it for that extension in its payment or shipping settings in place of the app icon (`logo_src`, else `assets/icon.*`). `gateway_logo_src` is shown with the card method when the app is its gateway. A tax or discount extension shows the app icon.

`subscriptions: true` on a payment extension is covered in `payment-extensions.md`. From `@swell/cli` 2.9.33 push warns about any other field: `gateway`, `carrier`, `method_logo_src` and `carrier_logo_src` are declared on the app record but nothing reads them, and a field the app record does not declare does nothing.

## Settings

Behave like ordinary app settings:

```typescript
const settings = await req.swell.settings();                       // default
const settings = await req.swell.settings(`${req.appId}/my-method`); // explicit
```

Mark fields `"public": true` to expose to checkout components (`settings` prop); provider secrets must remain non-public. Do not invent extension-specific settings APIs — the standard `req.swell.settings()` is the only access path.

A settings config's **name** is the file basename — `settings/my-method.json` deploys as name `my-method`. That name is both the settings group key passed to `req.swell.settings()` as `<appId>/<name>` and the key the Admin matches on. The Admin picks an extension's settings panel in this order:

1. If the app has exactly one settings config **and** exactly one extension, that config is used whatever its name.
2. Otherwise the config whose name equals the manifest's `setting` or, when `setting` is not set, the extension `id`. A `setting` that names no config does not fall back to the `id`.

Rule 2 takes `_` and `-` as the same, so an extension id `my_method` finds `my-method`. When no config matches, the panel shows "Navigate to app settings to configure this extension".

## .well-known files

Any app can serve files at `/.well-known/<path>`, such as a payment provider's Apple Pay domain association file (`payment-extensions.md`, "Wallets: Apple Pay and Google Pay") or `security.txt`. Put them under `.well-known/` in the app root, nested folders included. `swell app push` uploads them with the app's other files, `swell app dev` pushes each change, and they reach other environments and stores with the app's version. Needs `@swell/cli` 2.9.57.

- **Where.** On the store's domains: `<store>.swell.store`, its custom domains and the hosts of each environment, which serve the apps installed in that environment. On the app's address, `<store>--<install-id>--app.swell.store`, which serves that app's files only. Each app serves the files of its installed version, while it is active. `swell app push` installs the app in the test environment, so check its files on the app's address; the store's main domain serves them once the app is installed in Live.
- **Which file answers.** For each path: Swell's own paths first (the reserved paths below), then the built-in Apple Pay file (`apple-developer-merchantid-domain-association`) while the store's Apple Pay gateway is Stripe or Braintree, then the file of the earliest installed app that has one, else 404. The app's page in the dashboard shows "`.well-known/<path>` is served by <name>" for each of its files that another app's different file, or the built-in Apple Pay file, answers in its place; identical files count as one.
- **Response.** The content type push gives the file from its name (`text/plain` for `security.txt`, `application/octet-stream` for a name without an extension), with `X-Content-Type-Options: nosniff`, `Content-Security-Policy: sandbox` and `Cache-Control: no-cache`.
- **Reserved paths.** Push refuses `oauth-authorization-server`, `openid-configuration`, `oauth-protected-resource` and everything under it, `openai-apps-challenge`, and everything under `acme-challenge/`, `pki-validation/` and `cf-custom-hostname-challenge/`, with "`.well-known/<path>` is reserved by Swell: remove it from the app."
- **Size.** Each file is at most 100 KB (102,400 bytes); push refuses a larger one with "`.well-known/<path>` is over 100 KB."

## Design Checklist

Before authoring:

- Extension `type` and `id`, and the native flow that will select them.
- Whether a checkout component is needed: a payment method or a delivery option can have one inside it; tax and discount input comes from a placed checkout component.
- Which settings are credentials/options.
- How you'll prove activation: `swell inspect extensions app.<slug>.<extId>` → `action_owner`/`action`.

Then read the type-specific reference: `payment-extensions.md`, `shipping-extensions.md`, `tax-extensions.md` or `discount-extensions.md`.
