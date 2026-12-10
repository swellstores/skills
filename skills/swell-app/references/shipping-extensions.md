# Shipping Extensions

Bind an integration app into native order calculation to rate shipments. Read `app-integrations.md` first for manifest, binding model, and merchant activation basics.

## Critical Contracts

Two runtime traps no local check catches. Verify both before claiming a shipping extension is done.

### 1. Merchant Save activates dispatch on the carrier row

Merchant Save writes a carrier row at `/settings/shipments/carriers/app_<appId>_<extId>` with `enabled`, `extension_app_id` and `extension_config_id`. **All three are required for dispatch.** Multiple shipping carriers coexist.

The carrier row id is `app_<appId>_<extId>`, never the bare extension id. `<appId>` is the app's 24-char record id (`app_id` on the install), not the slug; `<extId>` is the manifest extension `id`. Reading `/settings/shipments/carriers/<extId>` returns nothing and is the standard way to wrongly conclude the merchant never activated. Dispatch itself scans every row in `carriers` and gates on the row's fields, not its id — a row written by hand under another id still fires — but merchant Save only ever writes the `app_<appId>_<extId>` id.

`swell app push` does not write any of these. Until the merchant performs the steps in §Merchant Activation, dispatch silently does not fire.

**Verify:** `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`. If `action_owner === "merchant"`, surface `action` verbatim and stop debugging.

### 2. Hook results merge into the calculation payload — they do not replace it

Declare `model.fields` for every top-level field returned. Return only fields the platform should mutate. When bound, the extension is authoritative for the fields it returns; native calculation can still run for non-extension services and carriers.

## Manifest

This excerpt shows the extension fields. Start with the scoped manifest in `app-integrations.md` and declare permissions for the implementation's Backend operations.

```json
{
  "type": "integration",
  "extensions": [
    { "id": "fedex-rates", "type": "shipping" }
  ]
}
```

## Hook Function Contract

`order.shipping` is a platform-owned model hook. Use an explicit `before:`/`after:` phase — a bare event defaults to `after`.

- **Event:** `order.shipping`, recommended phase `after` (the default).
- **`model.fields`:** `["shipment_rating"]`.
- **`req.data` carries:** shipping address, items, currency/locale, existing `shipment_rating.services`.
- **Return shape:** `{ shipment_rating: { services: [...] } }`.

**Read the cart from `{ ...req.data.$record, ...req.data }`, never from `req.data` alone.** On an update, `req.data` holds only the fields the write changed. When a shopper enters an address after adding items, `req.data.items` is absent and a handler reading `req.data.items ?? []` rates an empty parcel without any error. `$record` is the stored cart before the write; it is `null` when the cart is created in the same request, and spreading `null` is safe. `req.data` comes second so the fields this write changed win. A nested object that the write changed, such as `shipping`, arrives in `req.data` already merged with the stored one, so the shallow spread does not lose its other keys. The merged object also carries `$record`, `$event` and stored `__locale` keys: read from it, but never send it to a provider or return it.

Phase choice:

- `after:order.shipping` — default; add or replace services after native rating and the order webhook run.
- `before:order.shipping` — rare; mutate inputs before native rating.
- Both phases sit behind a shipment-params fingerprint. A save that changes nothing shipping-relevant (address, items, shipment settings) fires neither phase — that is a stale rating, not a broken function. A change of items alone re-rates only when the cart already has a `shipping.service`; without one the rating stays stale until checkout requests rates again with `shipment_rating: null`.

Preserve existing `shipment_rating.services` in `after:` unless intentionally replacing native rating. Keep service `id`s stable — downstream recalculation and display key off them.

Verify `req.data` shape against the contract above by logging it on first invocation via `swell logs --type function --app=.`; remove diagnostic logs before finalizing.

### Example

```typescript
export const config: SwellConfig = {
  extension: "fedex-rates",
  description: "Rate shipment",
  model: { events: ["after:order.shipping"], fields: ["shipment_rating"] },
};

export default async function (req: SwellRequest) {
  // req.data holds only the changed fields; the rest of the cart is in $record
  const cart = { ...req.data.$record, ...req.data };
  const quantity = (cart.items || []).reduce((sum, item) => sum + (item.quantity || 0), 0);

  // Keep the native services, replace ours
  const services = (cart.shipment_rating?.services || []).filter((s) => s.id !== "fedex_ground");

  return {
    shipment_rating: {
      services: [
        ...services,
        { id: "fedex_ground", name: "FedEx Ground", price: 5 + quantity, carrier: "fedex" },
      ],
    },
  };
}
```

Service objects need stable `id`, `name`, `price`; optional `description`, `carrier`, provider metadata. The platform adds `extension_app_id` and `extension_config_id` to every service the function adds, naming the app and the extension that rated it; a service the function received keeps the names it came with.

## Checkout Component

A shipping extension can ship one component for its delivery option: a checkout component (`checkout-components.md`) that Checkout V2 shows inside the option the extension rated, under its name and price, while the shopper has that option chosen. Choosing another option unmounts it. It suits a choice that belongs to the option, such as a delivery time or a pickup point.

- **Binding.** `config.extension` is `{ id }` of the `shipping` extension and `targets` is `[{ id: "checkout.delivery.methods" }]`. The component stands inside its option only: push refuses another checkout target, `Component '<Name>' is bound to extension '<id>'; it stands inside its option, at 'checkout.delivery.methods'. A component without extension stands at the other places.` One component per extension at this place: push refuses a second, `Extension '<id>' already has component '<Name>' at this place; an extension has one checkout component at each place. To rename '<Name>', push the app or its components folder, which removes it; a push of one component file keeps it.` Scaffold it with `swell create component <Name> --extension <extension id> --target checkout.delivery.methods -y`. Push refuses the target without the extension: `Target 'checkout.delivery.methods' needs extension: { id } of a shipping extension declared in swell.json`.
- **Activation.** Enabling the carrier in Settings → Shipping brings its component into its option, with no placement. The checkout editor lists it under Delivery methods, "Inside the option", where the merchant fills its placement settings. It has no Move and no Remove. A component the app adds in a later push shows in the option on its own.
- **Editor preview.** The checkout editor's preview lists a demo option of the carrier, named as the extension (else the app), at the demo's price; chosen, it shows the component with `context.preview` set to `true`, which shows sample data such as a sample pickup point (`checkout-components.md`, "In the editor's preview").
- **Context.** `context.method` is the chosen option, `{ id, name }`; `context.cart` is the cart; `context.target` is `checkout.delivery.methods`.
- **The choice.** The component keeps it in the app's own cart fields with `value` and `setValue`: declare them in `models/carts.json` and list them in `public_permissions.input.fields` (`checkout-components.md`, "The app's own fields").
- **Changing the cart.** `props.cart` has the swell-js cart methods, and `CheckoutComponentProps` types the props ([`checkout-components.md`, "Changing the cart"](checkout-components.md#changing-the-cart-propscart)).
- **Holding Continue.** `setValidity(message)` holds the delivery step's Continue until the shopper has chosen; the hold ends when the component unmounts. `readonly` is `true` while a payment runs.
- **Pricing by the choice.** The rate function reads the fields from `{ ...req.data.$record, ...req.data }.$app?.<app>`, `<app>` being the app's `id` in `swell.json`. When the app's own fields change on a cart, an order or a subscription whose delivery options came from the app, the platform rates it again in the same write, as it does when the address changes, whoever writes them: the checkout, the app's backend through the Backend API, or swell-js. An order's app fields pass to the subscriptions it starts, and a subscription's to the orders and invoices it makes. The function runs with the new value, and the option and the totals show the new price. Fields on the cart's items don't rate again. Continue first saves every unsaved value, so the order carries the price of the final choice.
- Any shopper can write any value to an input field, so the rate function prices an unknown value as it prices no choice.

The cart field, in `models/carts.json`:

```json
{
  "fields": { "slot": { "type": "string", "public": true } },
  "public_permissions": { "input": { "fields": ["slot"] } }
}
```

The component, shown inside the option the `slot-delivery` extension rates:

```tsx
// components/SlotDelivery.tsx
import { useEffect } from "preact/hooks";
import type { CheckoutContext, ComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "Delivery time of the scheduled delivery",
  extension: { id: "slot-delivery" },
  targets: [{ id: "checkout.delivery.methods" }],
  ui: true,
};

type Fields = { slot?: string };

export default function SlotDelivery({ value, setValue, setValidity, readonly }: ComponentProps<Fields, CheckoutContext>) {
  // Continue waits until the shopper picks a time
  useEffect(() => setValidity(value.slot ? null : "Choose a delivery time"), [value.slot, setValidity]);

  return (
    <swell-radio
      appearance="segmented"
      label="Delivery time"
      value={value.slot ?? ""}
      disabled={readonly}
      onchange={(event) => setValue({ ...value, slot: event.target.value })}
    >
      <swell-radio-option value="morning">Morning</swell-radio-option>
      <swell-radio-option value="evening">Evening</swell-radio-option>
    </swell-radio>
  );
}
```

The rate function prices the option by the saved time:

```typescript
// functions/slot-delivery-rate.ts
export const config: SwellConfig = {
  extension: "slot-delivery",
  description: "Rate the scheduled delivery by the delivery time the shopper picked",
  model: { events: ["after:order.shipping"], fields: ["shipment_rating"] },
};

export default async function (req: SwellRequest) {
  const cart = { ...req.data.$record, ...req.data };
  // The component's field: delivery_slots is the app's id in swell.json
  const slot = cart.$app?.delivery_slots?.slot;
  const services = (cart.shipment_rating?.services || []).filter((s) => s.id !== "scheduled");

  return {
    shipment_rating: {
      services: [...services, { id: "scheduled", name: "Scheduled delivery", price: slot === "evening" ? 13 : 8 }],
    },
  };
}
```

## Settings

Provider credentials are ordinary app settings, read with `req.swell.settings()`. `app-integrations.md` § Settings covers reading one of several settings groups and which config the Admin renders as the extension's panel.

## Merchant Activation

`swell app push` does not activate the extension. Code-only agents cannot perform these steps; surface them to the user when an extension is freshly deployed.

1. Install the app in the store.
2. Open Settings → Shipping. The extension appears as a row.
3. *(Optional)* Open the extension's settings dialog, fill in provider credentials, and Save the dialog (writes the per-extension app settings).
4. Toggle the row on and click **Save changes** at the page level.

Step 4 writes a carrier row at `/settings/shipments/carriers/app_<appId>_<extId>`: `enabled = true` plus hidden `name`, `extension_app_id` (the 24-char app record id) and `extension_config_id` (the extension id). **`enabled` + `extension_app_id` + `extension_config_id` all required** for dispatch. Without these fields, `order.shipping` does not dispatch to the extension. The same step brings the extension's component, if it has one, into the options it rates.

## Verification & Common Mistakes

Verify in order:

1. `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`.
2. Changing the shipping address or cart contents fires the function.
3. Returned fields persist on the calculated record (`shipment_rating.services`).
4. `swell logs --type function --app=.` shows the invocation and provider response.
5. With a component: in Checkout V2, choosing the extension's option shows the component inside it, and a choice that changes the price shows the new price on the option and in the totals.

Common mistakes:

- Treating `order.shipping` as an ordinary async model event.
- Forgetting `config.extension`, or setting it to a value that doesn't equal the manifest extension `id` — the function misses extension-scoped dispatch.
- Returning a full provider response instead of the narrow merge fields.
- Saving the extension settings dialog but forgetting to toggle `enabled` on the carrier row.
- Reading `/settings/shipments/carriers/<extId>`, finding nothing, and reporting the extension unactivated — the row id is `app_<appId>_<extId>`.
