# Tax Extensions

Bind an integration app into native order calculation to calculate taxes. Read `app-integrations.md` first for manifest, binding model, and merchant activation basics.

## Critical Contracts

Two runtime traps no local check catches. Verify both before claiming a tax extension is done.

### 1. Merchant Save activates dispatch on `/settings/taxes`

Merchant Save writes `extension_app_id` and `extension_config_id` on the top-level `/settings/taxes`. It is one slot, so the tax extension is a singleton: toggling another tax extension on auto-replaces this one.

`swell app push` does not write either. Until the merchant performs the steps in §Merchant Activation, dispatch silently does not fire.

**Verify:** `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`. If `action_owner === "merchant"`, surface `action` verbatim and stop debugging.

### 2. Hook results merge into the calculation payload — they do not replace it

Declare `model.fields` for every top-level field returned. Return only fields the platform should mutate. When bound, the extension is authoritative for the fields it returns; the platform falls back to its internal tax rules only when no extension is bound.

## Manifest

This excerpt shows the extension fields. Start with the scoped manifest in `app-integrations.md` and declare permissions for the implementation's Backend operations.

```json
{
  "type": "integration",
  "extensions": [
    { "id": "tax-service", "type": "tax" }
  ]
}
```

### Product tax codes

A provider that classifies products by a code of its own (a tax code, category or TIC) declares `product_tax_code` on the extension. The dashboard then shows the product's **Tax code** field (the product's `tax_code`) with the app's icon, the `label` and a "Find tax codes" link to `reference_url`. It does so for the tax app chosen in Settings → Taxes, or, while none is chosen, for an installed one that declares it. Without the declaration the field is hidden, except on a product that already has a code and for the AvaTax and TaxJar integrations.

```json
{
  "id": "tax-service",
  "type": "tax",
  "product_tax_code": {
    "label": "Tax category",
    "reference_url": "https://example.com/tax-codes"
  }
}
```

- `label`: the field's label, up to 50 characters; `Tax code` when omitted.
- `reference_url`: where merchants look up the provider's codes. Only an `http` or `https` URL is saved; any other is refused with `Invalid url`.
- Cart and order items carry `product_id`, not the code. Read the products' codes with `req.swell.get('/products', { where: { id: { $in: productIds } }, fields: 'tax_code' })`, which needs `read_products` in `permissions`, and send the provider's default for a product without one.

## Hook Function Contract

`order.taxes` is a platform-owned model hook. Use an explicit `before:`/`after:` phase — a bare event defaults to `after`.

- **Event:** `order.taxes`, recommended phase `before` (preferred).
- **`model.fields`:** `["items", "taxes"]`.
- **`req.data` carries:** items, currency/locale.
- **Return shape:** `{ items: [{id, taxes: [...]}], taxes: [{id, name, amount}] }`.

**Read the cart from `{ ...req.data.$record, ...req.data }`, never from `req.data` alone.** On an update, `req.data` holds only the fields the write changed. When a shopper enters an address after adding items, `req.data.items` is absent and a handler reading `req.data.items ?? []` sees an empty cart without any error. `$record` is the stored cart before the write; it is `null` when the cart is created in the same request, and spreading `null` is safe. `req.data` comes second so the fields this write changed win. A nested object that the write changed, such as `shipping`, arrives in `req.data` already merged with the stored one, so the shallow spread does not lose its other keys. The merged object also carries `$record`, `$event` and stored `__locale` keys: read from it, but never send it to a provider or return it.

Phase choice:

- Binding — not phase — is what disables native tax calculation. Once `/settings/taxes.extension_app_id` is set, `applyTaxRules` and the tax integration webhooks are skipped for **both** phases, so an `after:` handler has no native result to coexist with.
- `before:order.taxes` — runs after existing taxes are cleared and before the order webhook. Prefer this one.
- `after:order.taxes` — runs after the order webhook.
- A recalculation where no tax-relevant field changed fires neither phase. The app's own fields on a cart or an order are tax-relevant ("Shopper Input").

Bind one phase, not both — both receive the same extension dispatch, so a two-phase app calls the provider twice per calculation.

Return both per-item assignments and order-level totals when the provider supplies them. Keep tax `id`s stable — downstream recalculation and display key off them.

Verify `req.data` shape against the contract above by logging it on first invocation via `swell logs --type function --app=.`; remove diagnostic logs before finalizing.

### Example

```typescript
export const config: SwellConfig = {
  extension: "tax-service",
  description: "Calculate taxes",
  model: { events: ["before:order.taxes"], fields: ["items", "taxes"] },
};

export default async function (req: SwellRequest) {
  // req.data holds only the changed fields; the rest of the cart is in $record
  const cart = { ...req.data.$record, ...req.data };
  const item = cart.items?.[0];
  if (!item) return {};
  return {
    items: [
      { id: item.id, taxes: [{ id: "provider_tax", amount: 5 }] },
    ],
    taxes: [
      { id: "provider_tax", name: "Sales Tax", amount: 5 },
    ],
  };
}
```

## Shopper Input

A tax extension has no component place of its own. Shopper input that changes taxes, such as a VAT ID or an exemption certificate number, comes from an ordinary checkout component the merchant places (`checkout-components.md`), which saves it in the app's own fields on the cart.

- The tax function reads those fields from `{ ...req.data.$record, ...req.data }.$app?.<app>`, `<app>` being the app's `id` in `swell.json`.
- When a write changes the own fields of the app bound in `/settings/taxes` on a cart, an order or a subscription, the platform applies taxes again in the same write, as it does when the address changes, so the save's answer carries the new totals. Keep such input on the cart, not on its items.
- Any shopper can write any value to an input field: have the provider check an ID or certificate before it exempts the order.

The component and its cart field (`vat_id` in `models/carts.json`, listed in `public_permissions.input.fields`):

```tsx
// components/VatId.tsx
import type { CheckoutContext, ComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "VAT ID for a business purchase",
  targets: [{ id: "checkout.payment.*" }],
  ui: true,
};

type Fields = { vat_id?: string };

export default function VatId({ value, setValue, readonly }: ComponentProps<Fields, CheckoutContext>) {
  return (
    <swell-input
      label="VAT ID"
      value={value.vat_id ?? ""}
      readonly={readonly}
      onchange={(event) => setValue({ ...value, vat_id: event.target.value.trim() })}
    />
  );
}
```

The tax function reads it:

```typescript
export default async function (req: SwellRequest) {
  const cart = { ...req.data.$record, ...req.data };
  // The VatId component's field: tax_service is the app's id in swell.json
  const vatId = cart.$app?.tax_service?.vat_id;
  // ...send vatId with the items to the provider, which checks it before it exempts the order...
}
```

## Settings

Provider credentials are ordinary app settings, read with `req.swell.settings()`. `app-integrations.md` § Settings covers reading one of several settings groups and which config the Admin renders as the extension's panel.

## Merchant Activation

`swell app push` does not activate the extension. Code-only agents cannot perform these steps; surface them to the user when an extension is freshly deployed.

1. Install the app in the store.
2. Open Settings → Taxes. The extension appears as a row.
3. *(Optional)* Open the extension's settings dialog, fill in provider credentials, and Save the dialog (writes the per-extension app settings).
4. Toggle the row on and click **Save changes** at the page level.

Step 4 writes top-level `/settings/taxes.{extension_app_id, extension_config_id}` and replaces any prior active tax extension. Without these fields, `order.taxes` does not dispatch to the extension, and the platform falls back to its internal tax rules.

## Verification & Common Mistakes

Verify in order:

1. `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`. `not selected` means another tax extension is currently bound — toggling this one on auto-disables that one.
2. Triggering an order or cart recalculation fires the function.
3. Returned fields persist on the calculated record (`items[].taxes` and `taxes[]`).
4. `swell logs --type function --app=.` shows the invocation and provider response.

Common mistakes:

- Binding a component to the tax extension with `config.extension` — tax has no component place; a placed checkout component collects the shopper's input.
- Treating `order.taxes` as an ordinary async model event.
- Forgetting `config.extension`, or setting it to a value that doesn't equal the manifest extension `id` — the function misses extension-scoped dispatch.
- Returning a full provider response instead of the narrow merge fields.
- Returning tax totals without item-level tax details when downstream flows expect item taxes.
- Binding `after:order.taxes` expecting to post-process a native result — binding already suppressed it.
- Assuming dispatch isn't competing — only one tax extension is active at a time.
- Reading products' `tax_code` without declaring `product_tax_code` — merchants don't see the Tax code field to set the codes.
