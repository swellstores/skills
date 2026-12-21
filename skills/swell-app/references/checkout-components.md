# Checkout components

A checkout component is an app component that the merchant places in Swell's hosted checkout. It renders at a named place of the page, reads the cart, changes it with the swell-js cart methods, keeps the app's own fields on the cart and its items, calls the app's backend with a token that names the cart, and can hold a step's button. It is built like every component (`components.md`: files, build limits, layout) and runs in the same cross-origin iframe.

Places render in Checkout V2, the checkout version the merchant picks in the dashboard's checkout settings. The classic checkout renders only payment components in `checkout.payment.methods`. Three places belong to an extension and take components bound to it with `extension: { id }`, which come with the extension the merchant enables: `checkout.payment.methods`, the body of an app's own payment method, `checkout.payment.button`, that method's own Pay button (`payment-extensions.md`), and `checkout.delivery.methods`, the body of a delivery option a shipping extension rated (`shipping-extensions.md`).

Requires `@swell/apps-sdk` 2.2.0, `@swell/app-types` 1.5.1 and `@swell/cli` 2.9.53, or later.

## Declare where it can work

```tsx
export const config = {
  description: "Gift option with a message for the recipient",
  targets: [{ id: "checkout.*" }],
};
```

- `targets` lists the places where the component works; the merchant picks where it stands among them, and the editor offers it only at the places its targets cover.
- A target is a mask, a place id, or an inside place: `checkout.summary.items` inside each cart item on the checkout steps, `checkout.confirmation.items` inside each item of the order on the order page. A mask covers every `before` and `after` place whose id starts with its prefix. An inside place is named in full, so a component that also works inside cart items lists it as well: `targets: [{ id: "checkout.*" }, { id: "checkout.summary.items" }, { id: "checkout.confirmation.items" }]`.

| Mask | Covers |
| --- | --- |
| `checkout.*` | every `before` and `after` place of the checkout |
| `checkout.contact.*`, `checkout.delivery.*`, `checkout.payment.*` | the places of that step |
| `checkout.summary.*` | the places of the order summary on the checkout steps |
| `checkout.confirmation.*` | the places of the page after the order is placed, its order summary included |

- Scaffold: `swell create component GiftMessage --target 'checkout.*' -y` (quote the `*` for the shell). Repeat `--target` for more targets.
- `description` shows in the editor next to the component's title, which is its name in words: `GiftMessage` reads "Gift message".
- Push refuses an unknown target with `Unknown component target '<id>'.` followed by the masks and places the platform accepts.

## Places

A place id is `checkout.<section>.before` or `checkout.<section>.after`, and the ids are the same in both step layouts (all steps on one page, or a page per step). The table follows the groups of the checkout editor, in page order.

| Group | Section | Places | Shows |
| --- | --- | --- | --- |
| Header | Header | `checkout.header.before`, `.after` | on every page |
| Header | Express checkout | `checkout.express.before`, `.after` | when the cart offers express wallets |
| Contact | Email | `checkout.contact.email.before`, `.after` | for a guest; a signed-in shopper has no email field |
| Contact | Sign-up checkboxes | `checkout.contact.optins.before`, `.after` | when the store offers email or SMS sign-up |
| Contact | Continue button | `checkout.contact.submit.before`, `.after` | |
| Delivery | Address | `checkout.delivery.address.before`, `.after` | kept out of sight while the shopper picks up |
| Delivery | Delivery methods | `checkout.delivery.methods.before`, `.after`; `checkout.delivery.methods` inside the chosen option, for the component of the shipping extension that rated it | |
| Delivery | Pickup | `checkout.delivery.pickup.before`, `.after` | when the cart offers pickup |
| Delivery | Continue button | `checkout.delivery.submit.before`, `.after` | |
| Payment | Payment methods | `checkout.payment.methods.before`, `.after`; `checkout.payment.methods` inside the chosen method, for the component of its payment extension | when the order needs a payment |
| Payment | Billing address | `checkout.payment.billing.before`, `.after` | |
| Payment | Order note | `checkout.payment.note.before`, `.after` | when the store shows the order note |
| Payment | Pay button | `checkout.payment.submit.before`, `.after`; `checkout.payment.button` in place of the Pay button while the chosen method has a component there, for the component of its payment extension | |
| Order summary | Cart items | `checkout.summary.items.before`, `.after`; `checkout.summary.items` inside each item | on the checkout steps |
| Order summary | Discount code | `checkout.summary.coupon.before`, `.after` | on the checkout steps, when the store takes coupons or gift cards or has a discount app on |
| Order summary | Totals | `checkout.summary.totals.before`, `.after` | on the checkout steps |
| Order placed | Thank-you message | `checkout.confirmation.title.before`, `.after` | on the order page |
| Order placed | Order details | `checkout.confirmation.details.before`, `.after` | on the order page |
| Order placed | Continue shopping | `checkout.confirmation.actions.before`, `.after` | on the order page |
| Order placed | Order summary | `checkout.confirmation.summary.before`, `.after`, around the whole summary | on the order page |
| Order placed | Cart items | `checkout.confirmation.items.before`, `.after`; `checkout.confirmation.items` inside each item of the order | on the order page |
| Order placed | Totals | `checkout.confirmation.totals.before`, `.after` | on the order page |
| Footer | Footer | `checkout.footer.before`, `.after` | on every page |

- The `checkout.summary.*` places show on the checkout steps only. The order page's summary has its own places, under Order placed, so a component that belongs in both summaries targets both.
- The Delivery step, and its places, exist for carts with items to ship.
- A place moves and disappears with its section. `checkout.contact.email.after` and `checkout.contact.optins.before` stand in the same spot, but only the first leaves with the email field.

## Placement

- The merchant arranges components in the dashboard's checkout editor, on the Apps tab: a tree of the checkout's groups and sections, where they add a component at a place its `targets` cover, move it, remove it and fill in its placement settings. Shoppers see the arrangement once the merchant publishes it.
- The editor lists the components of the store's installed apps, at the installed version. A component can be placed several times: each placement is its own frame with its own settings.
- An extension has one component at each of its places. A payment method's component comes with the payment method the merchant enables, and a delivery option's component with the carrier, without a placement. The editor lists them under Payment methods, "Inside the method", and Delivery methods, "Inside the option", where the merchant fills their placement settings; they have no Move and no Remove. A payment method's own Pay button is in the Payment methods card too, as showing in place of the Pay button while its payment method is chosen. A component bound to an extension stands only at its type's places, inside its option and for a payment method also as its own Pay button, and push refuses its other checkout targets (`payment-extensions.md`, `shipping-extensions.md`).
- In the editor's preview the component runs on the merchant's test cart as on a shopper's checkout ("In the editor's preview"). A component that fails to load shows its name in its place there, and leaves nothing on a shopper's page.

## Props

| Prop | In a checkout place |
| --- | --- |
| `context` | A `CheckoutContext`, below. |
| `value` | The app's own fields on the cart; inside an item (`checkout.summary.items`, `checkout.confirmation.items`) on that item; elsewhere on the order page on the order. `{}` when there are none. |
| `setValue(value)` | Sets the app's own fields, the whole value with the change ("The app's own fields"). |
| `config.settings` | The placement's settings ("Placement settings"). |
| `settings` | The app's public settings. |
| `readonly` | `true` while a payment runs and on the order page. |
| `locale` | The shopper's language, else the store's (`en-US`, `de`). It follows the shopper's pick without a remount. |
| `setValidity(message)` | Holds a button ("Holding a step"). |
| `fetch` | Carries the checkout component token ("Calling the app's backend"). |
| `cart` | The swell-js cart methods, on the checkout steps; none on the order page ("Changing the cart: `props.cart`"). |
| `on("error", handler)` | The checkout refused a `setValue` write: `handler({ message })`. |
| `ui` | The checkout's kit configuration; in the order summary, the summary's own. |
| `params` | `{}`. |
| `call` | Deprecated: it offers only `createIntent` and `getIntent`; use `props.payment`. Any other name rejects with `Unknown host action "<name>"`. |

A component mounts once and stays while its section can show. A cart change re-renders it with a new `context`, and a step that is not open keeps it loaded, out of sight. Frames load after the checkout has rendered, the ones in view first, and the checkout works while they load.

## Context

`context` is a `CheckoutContext`. The types come from `@swell/app-types`, and `@swell/apps-sdk/components` re-exports them as `CheckoutContext`, `CheckoutCart`, `CheckoutCartItem` and `CheckoutOrder`; the types list every readable field.

| Field | What it is |
| --- | --- |
| `target` | The place the component stands in, e.g. `checkout.summary.totals.before`. A component placed at several places can adapt to each. |
| `cart` | The cart's public fields: items, totals and `currency`, coupon, discounts (a discount app's with `name` and `shipping`, `discount-extensions.md`), gift cards with the `id` that `removeGiftcard` takes, the shipping address with the chosen service, the delivery options offered, the billing address and method, the signed-in account. It has no store settings, no identifiers that address the cart, and no app's fields. |
| `step` | The step the shopper has open: `contact`, `delivery` or `payment`; `confirmation` on the order page. |
| `item` | In `checkout.summary.items` and `checkout.confirmation.items`: that cart item. |
| `method` | In `checkout.delivery.methods`: the chosen delivery option, `{ id, name }`; `id` is the service `id` the extension's rate function returned (`shipping-extensions.md`). |
| `order` | On the order page: the placed order, with its `number`, items, totals and addresses. |
| `domain` | The hostname of the checkout page, its custom domain when it has one (`components.md`, "Props"). |

The context comes from the shopper's browser. Show it, but read the cart on the server before anything that grants value ("Calling the app's backend").

## In the editor's preview

The checkout editor's preview is the checkout on the merchant's test cart, the page the editor's Preview button opens, with the editor's unsaved changes shown over it. Every component there, placed or brought by a payment method or a carrier, runs as on a shopper's checkout: `props.fetch` carries a component token that names the test cart, `setValue` writes and `props.cart` methods change the test cart, the delivery options are the ones the rate functions return for it, and payments run as on the live checkout. The component needs no code of its own for the editor.

## The app's own fields: `value` and `setValue`

The app declares its fields on carts in `models/carts.json`. A public field is readable in `value`; a field listed in `public_permissions.input.fields` is writable from the checkout. A field for each cart item is declared inside `items` and listed as `items.<field>`:

```json
{
  "fields": {
    "gift": { "type": "bool", "public": true },
    "gift_message": { "type": "string", "maxlength": 200, "public": true },
    "items": {
      "fields": {
        "gift_wrap": { "type": "bool", "public": true }
      }
    }
  },
  "public_permissions": {
    "input": { "fields": ["gift", "gift_message", "items.gift_wrap"] }
  }
}
```

- Inside an item (`checkout.summary.items`, `checkout.confirmation.items`), `value` and `setValue` work on that item's fields; elsewhere on the cart's. An item takes only the fields declared inside `items`.
- `setValue(value)` sets the whole value, so pass it with the change: `setValue({ ...value, gift_message })`. The component shows the new value at once. The checkout saves only the fields that changed, so fields the app's backend writes can stay in the value. To clear a field, set it to an empty value such as `''` or `false`.
- Every other place of the same app shows the new value at once. The checkout saves the latest value once it has not changed for 500 ms, in one request per app; Continue and Pay first send every unsaved value and wait for the answers.
- When the server refuses a write, the checkout restores the saved value in every place, sends the writer an `error` event with the server's `message`, and keeps the shopper on the step with "We couldn't save your changes. Please try again." The server accepts the app's input fields only; any other field fails with ``You are not allowed to update `$app.<app>.<field>` ``.
- One app's fields on one cart, its items included, take at most 4,096 bytes as JSON.
- A component sees its own app's fields only; other apps' fields are in neither `value` nor `context`.
- The fields are copied from the cart and its items to the order. On the order page `value` is the order's fields, and inside an item that item's, read-only. To show them in the dashboard, declare the same fields in `models/orders.json` and add a content field (`content-models.md`).
- Any shopper can write any value to an input field through the public checkout API. Check it in the app's functions before acting on it.

## Placement settings

A component declares the settings the merchant fills in for each placement in `config.settings`: a flat array of fields.

| Field key | Value |
| --- | --- |
| `id` | Required. The key of the value in `props.config.settings`. |
| `type` | Required. `text`, `boolean` or `number`: the editor shows a text box, a switch or a number box. |
| `label`, `description`, `placeholder` | Optional: the input's label, the help under it, and the text of an empty text or number box. |

Push refuses any other key, such as `default` or `required`: `Component setting '<id>' sets '<key>'. Component settings take id, type, label, description, placeholder.`

- Every other type, any `ui`, and field groups or rows are refused on push, with an error naming the field: ``Component setting '<id>' is of type '<type>'. Component settings are text, boolean and number fields.``
- The values reach the component as `props.config.settings`, keyed by field id, and a change in the editor re-renders it without a reload. A field the merchant leaves empty, or a switch left off, is missing. The third type parameter of `ComponentProps` types them.
- The values are public: the checkout sends them to every shopper. Keep secrets out of them.
- `props.settings` stays the app's public settings, the same for every placement.

## Holding a step: `setValidity`

`setValidity(message)` holds the button of the step the place belongs to, Continue or Pay, shows the message above it and keeps the shopper on that step; `setValidity(null)` releases it. A place outside the steps (header, express checkout, order summary, footer) holds Pay. On the order page it holds nothing.

A hold guides the shopper and enforces nothing: Pay works before a frame has loaded, and a shopper can place an order without the checkout page. Back a rule that matters with a check in the app's functions.

## Calling the app's backend: `props.fetch`

On the checkout's pages, `props.fetch` adds the checkout component token to requests to relative URLs, which reach the app's own origin. A route function of the app accepts the call without a secret key and gets the verified caller in `req.swellContext`: `surface: 'checkout'`, `cartId`, the cart this checkout addresses, `accountId`, the signed-in shopper (unset for a guest), `checkoutHost`, the host of the checkout page the component runs on, unset when Swell can't confirm the store is served on it, `appHost`, the host of the app's own address the call came through, where its component frame runs, and `storeUser: null`. Both hosts are `host[:port]`, lowercase, with the port only when the address has one; Swell verifies them like the rest, so a function can act on them, such as setting up a payment provider for those hosts (`payment-extensions.md`, "Wallets: Apple Pay and Google Pay"). A function gets them once the app is pushed with `@swell/cli` 2.9.59. A frontend's `/app-api` handler reads the same values with `verifySwellContext` from `@swell/apps-sdk`, the hosts from 2.2.9. The function then reads the cart with the app's own permissions (`read_carts`). After the order is placed, the cart's `order_id` names the order.

```ts
// functions/points.ts
export const config: SwellConfig = {
  description: "Points the cart earns, for the checkout component",
  route: { methods: ["get"] },
};

export async function get(req: SwellRequest) {
  const caller = req.swellContext;
  if (caller?.surface !== "checkout" || !caller.cartId) {
    throw new SwellError("Checkout component calls only", { status: 403 });
  }
  // The cart from the store, not the one the browser has
  const cart = await req.swell.get(`/carts/${caller.cartId}`);
  return { points: Math.floor(cart?.grand_total ?? 0) };
}
```

```tsx
// components/LoyaltyPoints.tsx
import { useEffect, useState } from "preact/hooks";
import type { CheckoutContext, ComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "Loyalty points the order earns",
  targets: [{ id: "checkout.summary.*" }],
  ui: true,
};

export default function LoyaltyPoints({ context, fetch }: ComponentProps<unknown, CheckoutContext>) {
  const [points, setPoints] = useState<number | null>(null);
  // Asked again when the total changes
  useEffect(() => {
    fetch("/functions/<app_id>/points")
      .then((res) => (res.ok ? res.json() : null))
      .then((data: { points: number } | null) => setPoints(data?.points ?? null))
      .catch(() => setPoints(null));
  }, [fetch, context.cart.grand_total]);
  if (!points) return null;
  return <swell-text type="strong">You'll earn {points} points with this order</swell-text>;
}
```

Once a `props.fetch` request to the app's own origin other than `GET` and `HEAD` settles, from any checkout component, a payment method's and a delivery option's included, the checkout reads the cart again, once for requests that settle close together. A change the app's backend made to the cart then shows on the page and in every component's `context.cart`. The checkout also reads the cart again as the shopper opens a step and before Pay.

## Changing the cart: `props.cart`

Every component on the checkout steps changes the cart through `props.cart`, the swell-js cart methods: a placed one, a carrier's inside its delivery option and a payment method's, inside its method or as its own Pay button. Each returns a promise of the new `CheckoutCart`. A payment method's own Pay button also has `submitOrder({ billing })`, which places the order (`payment-extensions.md`, "A method's own Pay button").

| Method | What it does |
| --- | --- |
| `addItem(item)` | Adds a line, or adds to the line of the same product, variant and options. |
| `updateItem(id, item)` | Changes the line `id`, such as its `quantity`. |
| `removeItem(id)` | Removes the line `id`. |
| `setItems(items)` | Replaces every line in one write. |
| `applyCoupon(code)`, `removeCoupon()` | Applies a code, a gift card's as the gift card, else a coupon's, else one a discount app takes (`discount-extensions.md`), or removes the coupon. |
| `applyGiftcard(code)`, `removeGiftcard(id)` | Applies a gift card, or removes the one `id` names in `context.cart.giftcards`. |

- An item takes `product_id`, `variant_id`, `options`, `quantity`, `metadata`, and `id` to name a line. The server sets every price and applies the store's rules: stock, purchase limits, coupon conditions.
- A component on the order page has no `props.cart`, as its cart is the placed order; check for it before use. A component the steps show mounts again as the order is placed, without it.
- The checkout runs each method in turn with the shopper's own cart changes, after a payment in progress ends. A method resolves once the page and every component's `context.cart` show the new cart.
- A payment method's own component works during Pay, so while its payment runs a method it calls rejects at once with "The cart can't change while the payment runs." Other components' calls wait for the payment to end.
- A refusal rejects with the server's message, such as an invalid coupon, and the checkout shows nothing of it: the component shows the message. A line or gift card the cart no longer has rejects with "Item not found" or "Gift card not found". Once the cart became an order, a method rejects with "The order is placed".
- A method whose change the server saved but whose new cart could not be read rejects with "The change was saved, but the cart could not be read again"; calling it again would make the change twice.
- The cart methods run from the shopper's browser and the shopper can call the same checkout API, so an app's backend checks the cart before it grants anything for what a method added.
- Types: `CheckoutComponentProps` from `@swell/apps-sdk/components` types the props of a placed component and a carrier's, `PaymentComponentProps` a payment method's, `CheckoutCartMethods` the methods, `PaymentCartMethods` a payment method's with `submitOrder`, `PaymentCheckoutMethods` its button's `checkout.validate` and `CheckoutCartItemInput` an item.

```tsx
// components/ProtectionPlan.tsx
import { useState } from "preact/hooks";
import type { CheckoutComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "Offers the protection plan in the order summary",
  targets: [{ id: "checkout.summary.*" }],
  ui: true,
  settings: [{ id: "product_id", type: "text", label: "Protection plan product ID" }],
};

export default function ProtectionPlan({ cart, context, readonly, config }: CheckoutComponentProps<unknown, { product_id?: string }>) {
  const plan = config.settings.product_id;
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");
  if (!cart || !plan || context.cart.items.some((item) => item.product_id === plan)) return null;

  const add = () => {
    setBusy(true);
    setError("");
    cart
      .addItem({ product_id: plan, quantity: 1 })
      .catch((e: Error) => setError(e.message))
      .finally(() => setBusy(false));
  };
  return (
    <div style={{ display: "grid", gap: 8 }}>
      <swell-button variant="secondary" loading={busy} disabled={readonly} onclick={add}>
        Add protection
      </swell-button>
      {error && <swell-status type="danger">{error}</swell-status>}
    </div>
  );
}
```

## UI

Build the component from the Swell UI kit with `ui: true` in its `config` (`ui-kit.md`). The checkout passes its kit configuration, so `<swell-*>` elements draw the checkout's colors, fonts and radius; the order summary passes its own, which can differ from the main column's. The frame's text starts from the text around the place. Return `null` where the component has nothing to show, such as a cart item the app does not offer anything for.

## Example: a gift message with placement settings

The cart fields `gift` and `gift_message` from the model above, two placement settings, and a hold while a required message is missing.

```tsx
// components/GiftMessage.tsx
import { useEffect } from "preact/hooks";
import type { CheckoutContext, ComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "Gift option with a message for the recipient",
  targets: [{ id: "checkout.*" }],
  ui: true,
  settings: [
    { id: "label", type: "text", label: "Checkbox label", placeholder: "This order is a gift" },
    { id: "required", type: "boolean", label: "Ask for a message", description: "Holds the step until a gift has a message" },
  ],
};

// Input fields of models/carts.json
type Fields = { gift?: boolean; gift_message?: string };
type Settings = { label?: string; required?: boolean };

export default function GiftMessage(props: ComponentProps<Fields, CheckoutContext, Settings>) {
  const { context, value, setValue, setValidity, readonly } = props;
  const { label = "This order is a gift", required } = props.config.settings;
  const missing = Boolean(required && value.gift && !value.gift_message?.trim());
  useEffect(() => setValidity(missing ? "Write a message for the gift" : null), [missing, setValidity]);

  // The order page: what the shopper chose, read-only
  if (context.order) {
    return value.gift ? <swell-text>Gift message: {value.gift_message || "none"}</swell-text> : null;
  }
  return (
    <div style={{ display: "grid", gap: 12 }}>
      <swell-checkbox
        label={label}
        checked={Boolean(value.gift)}
        disabled={readonly}
        onchange={(event) => setValue({ ...value, gift: event.target.checked })}
      />
      {value.gift && (
        <swell-textarea
          label="Gift message"
          maxlength={200}
          value={value.gift_message ?? ""}
          readonly={readonly}
          oninput={(event) => setValue({ ...value, gift_message: event.target.value })}
        />
      )}
    </div>
  );
}
```

## Example: gift wrap for each cart item

The item field `gift_wrap`, placed inside each cart item of the summary: a checkbox on the checkout steps, "Gift wrapped" on the order page.

```tsx
// components/GiftWrap.tsx
import type { CheckoutContext, ComponentProps } from "@swell/apps-sdk/components";

export const config = {
  description: "Gift wrap for each item",
  targets: [{ id: "checkout.summary.items" }, { id: "checkout.confirmation.items" }],
  ui: true,
};

// An input field declared inside `items` of models/carts.json
type Fields = { gift_wrap?: boolean };

export default function GiftWrap({ context, value, setValue, readonly }: ComponentProps<Fields, CheckoutContext>) {
  // value is this item's fields: context.item is the item
  if (context.order) {
    return value.gift_wrap ? <swell-text type="caption">Gift wrapped</swell-text> : null;
  }
  return (
    <swell-checkbox
      size="small"
      label={`Gift wrap ${context.item?.product?.name ?? "this item"}`}
      checked={Boolean(value.gift_wrap)}
      disabled={readonly}
      onchange={(event) => setValue({ ...value, gift_wrap: event.target.checked })}
    />
  );
}
```

## Verify

- `swell inspect components --app=.` lists the component with its targets.
- In the dashboard's checkout editor, the Apps tab offers the component at the places its targets cover; place it and publish.
- In the checkout, a `setValue` survives a reload, and the order carries the fields: `swell api get /orders/<id>` shows them under `$app`.
