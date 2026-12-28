# Discount Extensions

Add an integration app's discounts to native order calculation. Swell's promotions, coupons, discount groups and cross-sell discounts apply first; then the platform asks each discount app the merchant has turned on for its discounts, and adds them to carts, orders and subscriptions. An app can also own codes that native coupons don't know. Several discount apps can be on at once. Read `app-integrations.md` first for manifest, binding model, and merchant activation basics.

## Critical Contracts

Runtime traps no local check catches. Verify each before claiming a discount extension is done.

### 1. Merchant Save turns the app on in `/settings/discounts.apps`

Merchant Save writes an entry in `/settings/discounts.apps`: `{ id: "app_<appId>_<extId>", name, extension_app_id, extension_config_id, enabled }`, the shape and id rule of a shipping carrier in `/settings/shipments.carriers` (`shipping-extensions.md`). `<appId>` is the app's 24-char record id, not the slug; `<extId>` is the manifest extension `id`. Several apps are on at once. An entry counts while it is `enabled`, its app is installed in the environment and turned on, and the installed version declares an extension with that `id` and `type: "discount"`.

`swell app push` does not write the entry. Until the merchant performs the steps in §Merchant Activation, the app is not asked.

**Verify:** `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`. If `action_owner === "merchant"`, surface `action` verbatim and stop debugging.

### 2. Apps add after native discounts, one after another

- **Native discounts apply as they would without apps.** Promotions, coupons, discount groups and cross-sell discounts take their amounts first. Discount groups govern native discounts only: a native discount never takes an app's entry off.
- **The apps that count are asked in the list's order.** Before it asks an app, the platform removes that app's earlier entries, so each answer is the app's whole set of discounts for the record. Each app sees the discounts so far in `req.data.discounts` and `items[].discounts`: native, cross-sell, written through the API, and the earlier apps' answers in this calculation.
- **Amounts are capped.** A line amount past what is left of the line after its discounts so far is cut down, so every line stays at or above zero. A shipping amount past what is left of `shipment_price` after the native shipment discount and the earlier apps is cut down.
- **Placed orders keep their discounts** when an app goes on or off (§Failures and Apps Going Off).

### 3. The platform takes discount fields from the answer and nothing else

The answer is not merged into the record. The platform reads the fields listed under "Hook Function Contract" and drops the rest of the answer, totals and other entry fields included. It stamps each entry with `extension_app_id` and `extension_config_id`, as it stamps the services a shipping extension rates, and adds the app's entries after the discounts so far: the native item discounts and the earlier apps' entries. Native shipping discounts apply once shipping is rated and come after the apps' entries in `discounts`.

### 4. Every answer is an object, within 10 seconds

Return an object from every call: `{}` when the app gives nothing for the record. An empty answer, `{}` or none at all, gives no discounts from that app. A thrown error, a status of 300 or more, or no answer within 10 seconds is a failure: a cart goes on without the app's discounts, and an order being placed is refused (§Failures and Apps Going Off). The 10 seconds can't be raised: `hook_timeout` is for app-defined collections only (`functions-hooks.md`). Apps run one after another on every cart write that asks them, so keep provider calls short and cache what doesn't change per cart.

## Manifest

This excerpt shows the extension fields. Start with the scoped manifest in `app-integrations.md` and declare permissions for the implementation's Backend operations. Scaffold with `swell create app <id> --type integration --integration-type discount --integration-id <extension id> -y`.

```json
{
  "type": "integration",
  "extensions": [
    { "id": "promo-engine", "type": "discount" }
  ]
}
```

## Hook Function Contract

Two platform-owned model hooks run for carts, orders and subscriptions. `order.discounts` is required; `order.shipment_discounts` is optional, and an app without it gives no shipping discounts.

| Event | Runs | Answer |
| --- | --- | --- |
| `order.discounts` | after promotions, coupons and cross-sell discounts, before shipping is rated | `{ discounts: [{ id, name, type? }], items: [{ id, discounts: [{ id, amount }] }] }`; a subscription's plan in `product_discounts: [{ id, amount }]` |
| `order.shipment_discounts` | after shipping is rated and native shipment discounts apply | `{ discounts: [{ id, name, amount, shipping: true, type? }] }` |

**Read the record from `{ ...req.data.$record, ...req.data }`, never from `req.data` alone.** On an update, `req.data` holds only the fields the write changed and what the platform adds for the call: `discounts` and `items` with the discounts so far. A write that changes the items carries no `coupon_code`, and a handler reading `req.data.coupon_code` gives the code no discount without any error. `$record` is the stored record before the write; it is `null` when the record is created in the same request, and spreading `null` is safe. The merged object also carries `$record` and `$event`: read from it, but never send it to a provider or return it.

The platform runs the extension's `before:` function of an event, then its `after:` function with the `before:` answer merged into `req.data`, and takes the last answer. A bare event is `after:`. Bind one function per event; the examples use `before:`.

### `order.discounts`

- **Called when** the items, their quantities or prices, the account, the currency or `coupon_code` change; when the own fields of a discount app that is on change (§Shopper Input); when a native entry of `discounts` changes, such as a promotion that starts to apply; when an order is placed, created or from a draft; and on a write with `$discounts: true`. Every app that counts is asked then. A write that changes none of these, such as a new address alone, keeps the discounts the record has.
- **Not called** for the orders and invoices a subscription makes (§Subscriptions and Renewals), for writes inside a `/:transaction`, and for `$restore` or `$migrate` writes.
- **`discounts[]`:** `id` (a non-empty string; a number is turned into one), `name` (the label the shopper sees) and `type: "coupon"` on the entry a code of the app's gives (§Codes). The platform drops other fields, other `type` values, a repeated `id`, an `id` another entry of the record has, and an `id` that starts with `cross_sell:`, which is the platform's. It sets each entry's `amount` to the sum of its line amounts. An id used only on lines gets an entry without a name.
- **`items[]`:** the record item's `id`, in any order, and its `discounts: [{ id, amount }]`. Unknown item ids are dropped. Line amounts add up to the item's `discount_total`, then the record's `discount_total`.
- **`product_discounts`:** on a subscription, its plan is a line of its own, answered as `[{ id, amount }]`.

Give ids a prefix of the app's own: the first entry with an id wins, so an app whose id an earlier app answered loses its entry.

### `order.shipment_discounts`

- **Called when** the record has a shipping price (`shipment_price > 0`) and `order.discounts` was asked in the same write, or the shipping service or its price changed. Without a shipping price it is not called: the apps' shipping parts are removed.
- **`req.data.discounts`** holds the discounts so far: the native ones, every app's item entries of this calculation, and the earlier apps' shipping entries. `req.data.shipment_discount` is the shipping discount so far. Read `shipment_price` and `shipping.service` from the merged record.
- **`discounts[]`:** entries with `shipping: true`, their `id`, `amount`, `name` and `type: "coupon"`; the platform drops entries without `shipping: true`. `shipment_discount` is the native amount plus the apps'.
- **An entry with the `id` of the app's own `order.discounts` entry is the same entry:** it gets `shipping: true`, and its `amount` is the sum of its line part and its shipping part. A code that takes off items and shipping, or gives only free shipping, is one entry.

Taxes are calculated again when the discount amounts of the lines change. `discount_total` counts lines only; the shipping part is in `shipment_discount`, already out of `shipment_total`.

Verify `req.data` shape against the contract above by logging it on first invocation via `swell logs --type function --app=.`; remove diagnostic logs before finalizing.

## Carts, Orders and Subscriptions

Both events run for all three. Tell them apart by the merged record:

- **A subscription** has `product_id` at its top: its plan, answered in `product_discounts`. `order_id` names the order it was made from.
- **A cart** has `checkout_id`.
- **An order** has neither. It is being placed when `draft` is not `true` and `$record` is `null` (created, with `cart_id` when it comes from a cart) or `$record.draft` is `true` (a draft submitted). A non-draft `$record` is a placed order being edited.

## Codes

A code is tried as a gift card, then as a native coupon. A code native coupons know is theirs: the apps see it with `coupon_id` set, formatted the way native coupons format codes, and can add discounts of their own; a `type: "coupon"` they answer for it becomes an ordinary entry. A code native coupons don't know goes to the apps while one counts. It reaches `order.discounts` as typed, without `coupon_id`: `SUMMER-2026` arrives with its dash and its case, so the app decides how it matches. Checkout V1, Checkout V2, the storefront API and the dashboard's order drafts trim surrounding spaces and change nothing else, and the checkout shows its code field while a discount app counts.

A code is new, and the apps decide on it, when:

- the write sets a code the record lacks, or another one;
- an order is created with a code, from a cart or directly, or a draft order with a code is submitted;
- the currency of a record with a code changes.

A subscription created from an order keeps the order's code without a check (§Subscriptions and Renewals). The apps decide on a new code native coupons don't know:

- **Accept:** an app's answer has an entry in `discounts` with `type: "coupon"`. The record keeps the code, as typed, and any app can be the one that accepts it.
- **Refuse with a reason:** `throw req.reject("coupon_expired", "Code expired")`. The next app is still asked. When none accepts the code, the first rejection refuses the write with `{ errors: { coupon_code: { message: "Code expired", code: "coupon_expired" } } }`.
- **Not found:** no app accepts the code and none rejects it, a failed app included. The write is refused with `{ errors: { coupon_code: { message: "Not found", code: "INVALID" } } }`.

A refused write leaves the record as it was. A new code set inside a `/:transaction`, where apps are not asked, is `Not found`. Setting an app's code on a record with a native coupon takes the coupon off. Checkout V1 and V2 show the app's message under the code field when the error's `code` is not `INVALID`, and their own text for `INVALID`. A storefront's `applyCoupon()` (`/cart/coupon`) rejects with `invalid_coupon_code`, its message the app's under the same rule and a fixed text otherwise. Give each refusal a code of its own and a message for the shopper.

Only the `order.discounts` answer accepts a code. A code that gives only free shipping answers its entry there with `type: "coupon"` and no line amounts, and `order.shipment_discounts` gives its amount under the same `id`.

On other writes the code stays without a check, and the app's `type: "coupon"` entry stays one while the record's code is the apps'. A code that gives nothing now, such as one whose minimum the cart falls below, stays on the record without an entry and is checked again when the order is placed. A rejection on such a write refuses the write itself with the app's code and message, as any `before:` hook's rejection does (`functions-hooks.md`, "Rejecting the mutation").

**Code uses.** The platform records no coupon use for an app's code. The app counts its uses itself, such as with an ordinary model event function on `order.submitted` that skips orders still `draft` and reads the order's `coupon_code` and its entry with `type: "coupon"`. The orders a subscription makes copy the subscription's code and discounts and carry `subscription_id`.

## Example

The pair gives 10% off what earlier discounts leave of every line, 5 off the first line for `SUMMER-2026` and free shipping for `FREESHIP`, and refuses `EXPIRED`. A native coupon's code, which has `coupon_id`, is left to the coupon.

```typescript
// functions/order-discounts.ts
export const config: SwellConfig = {
  extension: "promo-engine",
  description: "Add item and order discounts",
  model: { events: ["before:order.discounts"] },
};

interface Line {
  id: string;
  price: number;
  quantity: number;
  discounts?: { id: string; amount: number }[];
}

interface DiscountRecord {
  coupon_code?: string | null;
  coupon_id?: string | null;
  items?: Line[];
}

interface Entry {
  id: string;
  name: string;
  type?: "coupon";
}

interface LineAnswer {
  id: string;
  discounts: { id: string; amount: number }[];
}

const round = (value: number): number => Math.round(value * 100) / 100;

export default async function (req: SwellRequest) {
  // req.data holds only the changed fields; the rest of the record is in $record
  const record: DiscountRecord = { ...req.data.$record, ...req.data };
  // A code with coupon_id is a native coupon's
  const code = record.coupon_id ? null : record.coupon_code;

  if (code === "EXPIRED") {
    throw req.reject("coupon_expired", "Code expired");
  }

  const discounts: Entry[] = [{ id: "promo-engine-spring", name: "Spring sale: 10% off" }];
  const items: LineAnswer[] = (record.items ?? []).map((item) => {
    // The discounts so far: promotions, coupons, cross-sells and earlier apps'
    const taken = (item.discounts ?? []).reduce((sum, discount) => sum + discount.amount, 0);
    const left = Math.max(item.price * item.quantity - taken, 0);
    return { id: item.id, discounts: [{ id: "promo-engine-spring", amount: round(left * 0.1) }] };
  });

  if (code === "SUMMER-2026" && items.length > 0) {
    discounts.push({ id: "promo-engine-summer", name: "SUMMER-2026: 5 off", type: "coupon" });
    items[0].discounts.push({ id: "promo-engine-summer", amount: 5 });
  }
  if (code === "FREESHIP") {
    // Accepts the code; order.shipment_discounts gives its amount
    discounts.push({ id: "promo-engine-freeship", name: "Free shipping", type: "coupon" });
  }

  return { discounts, items };
}
```

```typescript
// functions/order-shipment-discounts.ts
export const config: SwellConfig = {
  extension: "promo-engine",
  description: "Add shipping discounts",
  model: { events: ["before:order.shipment_discounts"] },
};

interface ShippingRecord {
  coupon_code?: string | null;
  coupon_id?: string | null;
  shipment_price?: number;
}

export default async function (req: SwellRequest) {
  const record: ShippingRecord = { ...req.data.$record, ...req.data };
  if (record.coupon_id || record.coupon_code !== "FREESHIP") return {};

  // The id of the code's order.discounts entry: one entry, its amount capped by the platform
  return {
    discounts: [
      { id: "promo-engine-freeship", name: "Free shipping", amount: record.shipment_price ?? 0, shipping: true },
    ],
  };
}
```

## Shopper Input

A discount extension has no component place of its own: push refuses a checkout target for a component bound to it. Shopper input that changes discounts, such as a loyalty card number, comes from an ordinary checkout component the merchant places (`checkout-components.md`, "The app's own fields"), which saves it in the app's own fields on the cart.

- The discount function reads those fields from `{ ...req.data.$record, ...req.data }.$app?.<app>`, `<app>` being the app's `id` in `swell.json`.
- When a write changes the own fields of a discount app that is on, on a cart, an order or a subscription, the platform asks the apps again in the same write, and for shipping discounts when the record has a shipping price, so the save's answer carries the new totals. Keep such input on the cart, not on its items.
- Any shopper can write any value to an input field: have the app check a card number before it grants a discount.

```typescript
interface LoyaltyRecord {
  $app?: { promo_engine?: { loyalty_card?: string } };
}

export default async function (req: SwellRequest) {
  const record: LoyaltyRecord = { ...req.data.$record, ...req.data };
  // The component's field: promo_engine is the app's id in swell.json
  const cardNumber = record.$app?.promo_engine?.loyalty_card;
  // ...look the card up, then answer the discounts it grants...
  return {};
}
```

## Settings

Provider credentials are ordinary app settings, read with `req.swell.settings()`. `app-integrations.md` § Settings covers reading one of several settings groups and which config the Admin renders as the extension's panel.

## Merchant Activation

`swell app push` does not activate the extension. Code-only agents cannot perform these steps; surface them to the user when an extension is freshly deployed.

1. Install the app in the store.
2. Open Settings → Discounts, in the Selling group under Taxes. The extension appears as a row of the "Discount apps" card, with the app's icon, the extension's `name` and `description` (else the app's) and a switch.
3. *(Optional)* Open the row's settings dialog, fill in provider credentials, and Save the dialog (writes the per-extension app settings).
4. Toggle the row on and click **Save** at the page level.

Step 4 writes the app's entry in `/settings/discounts.apps` with `enabled: true`. Apps are asked in the order of the entries, which is the order of the card's rows: a new entry goes after the ones already there, the merchant drags rows to reorder them and saves, and switching an entry off and on keeps its place. Other discount apps stay on. Without an enabled entry, `order.discounts` does not dispatch to the extension, and the store's discounts are calculated without the app. Turning the app off in Apps or uninstalling it switches its entries off.

## Subscriptions and Renewals

- **A subscription asks the apps** as a cart does, with its plan answered in `product_discounts`. The apps decide what recurs.
- **A subscription created from an order** keeps the order's `coupon_code` without a new check, and the apps answer for the subscription, which carries `order_id`.
- **A discount driven by the app's own cart field repeats on renewals.** The app's fields on a cart are copied to its order and to the subscriptions the order creates, so the function gives the same discount to the subscription, and each renewal copies it. For a discount meant once, such as spent points, return `{}` when the merged record has a `product_id`.
- **A subscription created through the API** with a code native coupons don't know needs an app's `type: "coupon"` entry, as a cart does.
- **The orders and invoices a subscription makes** copy its `discounts`, `product_discounts`, `shipment_discount` and `coupon_code`; the apps are not asked for them. Entries of an app that no longer counts are left out of them. While no discount app counts, a copied code that native coupons don't know is dropped and the renewal goes through.

## Spending a balance

For points or another limited balance the app keeps, the discount function only prices the cart; the balance is taken when the order is placed.

- **Take nothing on a cart.** Carts are recalculated often and abandoned, and two of a customer's carts can show the same balance. Give the discount only when the cart has a signed-in customer.
- **Take it in a `before:order.submitted` hook** with `conditions: { draft: { $ne: true } }`, the last point where the app can refuse the order. Compare the order's entry with the cart's, because the balance may have changed since the shopper saw the total. Write the spend as a ledger entry that is unique per order (`data-models.md`, "Uniqueness"), then sum the entries again: when the balance is below zero, delete the entry and `throw req.reject(…)`. Taking first and checking after is what stops two orders placed at once from both spending it.
- **Catch every error in that hook and turn it into a rejection.** Only a rejection stops the order.
- **Give it back** on `order.canceled` and `order.refunded`. Hooks have no rollback: when the save fails after the hook ran, the entry stays without an order, so remove entries whose order doesn't exist.

## Failures and Apps Going Off

A failure is a thrown error, a status of 300 or more, or no answer within 10 seconds; for `order.discounts`, also an app with no function for the event.

- **A write to a cart or a draft order** goes on without the failed app's discounts, and the error is in the answer's `$function_errors.<app>` with `event: "order.discounts"` or `"order.shipment_discounts"`. The other apps still answer. A new code that no app accepts in that write is `Not found` (§Codes).
- **An order being placed, an edit of a placed order that asks the apps, and a write to a subscription that asks them** are refused when either function of an app fails: `{ errors: { discounts: { message: "Discounts could not be calculated", code: "INVALID" } } }`. The record keeps what it had. Deploy `order.discounts` before the merchant turns the app on.
- **A subscription created from an order** while an app fails is created with the order's code and without that app's discounts, the error recorded. While it has the apps' code and no entry of an app that counts, each of its later writes asks the apps again and goes on as it is while they still fail, until an app answers for it.
- **An app going off.** An app stops counting when its entry is switched off, the app is turned off or uninstalled, or the installed version no longer declares the extension. On carts, draft orders and subscriptions, its entries are removed on the record's next write, whatever the write changes; the other apps' entries stay, and the record keeps its `coupon_code`. New renewal orders and invoices leave them out.
- **Placed orders keep their discounts.** An app going on or off doesn't change a placed order's entries or totals. A later edit that changes its items asks the apps that are on then, and keeps the entries of apps that went off.
- **An order from a cart with no app on.** While no discount app counts, an order placed from a cart whose code has no `coupon_id` and that native coupons don't know drops the code and goes on. Such a code set directly is `Not found`.

## Verification & Common Mistakes

Verify in order:

1. `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`; it knows the `discount` type from `@swell/cli` 2.9.61. The binding it checks is `/settings/discounts/apps/app_<appId>_<extId>`. `not activated` means no entry, `app id mismatch` or `id mismatch` an entry that names another app or extension, `not enabled` an entry switched off or the app turned off, `not deployed` an installed version that doesn't declare the extension (`swell app push`), and `no handler` no `order.discounts` function: its action is `swell create function order-discounts.ts model -e order.discounts -y`, then set `extension: "<extId>"` in that function's config.
2. `swell api put '/carts/<id>' --body '{"$discounts":true}'` fires `order.discounts` of every app that is on, and `order.shipment_discounts` when the cart has a shipping price.
3. The cart's `discounts[]` carry the app's entries with `extension_app_id`, after the native item discounts, `items[].discounts` their line amounts, and `discount_total` and `shipment_discount` their sums.
4. `swell api put '/carts/<id>' --body '{"coupon_code":"<code>"}'` answers the cart with the code, or `errors.coupon_code` with the app's reason.
5. `swell logs --type function --app=.` shows the invocations and provider responses.

Common mistakes:

- Binding a component to the discount extension with `config.extension` — discount has no component place; a placed checkout component collects the shopper's input.
- Forgetting `config.extension`, or setting it to a value that doesn't equal the manifest extension `id` — the function misses extension-scoped dispatch.
- Reading `coupon_code` or the items from `req.data` alone.
- Treating a code with `coupon_id` as the app's — it is a native coupon's, and the app's `type: "coupon"` entry for it is an ordinary one.
- Computing amounts from full line prices when earlier discounts matter — the lines' `discounts` hold what promotions, coupons and earlier apps took, and the platform cuts what exceeds the line.
- Ids without a prefix of the app's own — an id another entry has is dropped.
- Accepting a code in `order.shipment_discounts` alone — a code is accepted by a `type: "coupon"` entry of the `order.discounts` answer.
- Matching codes in upper case only — the code arrives as the shopper typed it.
- Leaving out `name` — Checkout V2 lists the app's discounts by name, and unnamed ones under its generic discount label.
- Turning the app on before its `order.discounts` function is deployed — every order is refused.
- Expecting the platform to count the uses of the app's codes.
