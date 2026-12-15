# Payment Extensions

Payment extensions provide custom payment methods or card gateway behavior in an integration app. Use `app-integrations.md` first for shared manifest, settings, and hook semantics; this file covers the payment-specific contracts on top of those.

## Critical Contracts

Two payment-extension behaviors fail at runtime in ways no local check catches — not `swell schema`, not `swell app push`, not `npm run typecheck`. Verify both before claiming a payment extension is done.

### 1. `payment.charge` authorizes first, then captures the same payment

Every app payment method, a card gateway or an alternative method, is charged in the phases of the built-in methods, following the store's order settings:

- **Authorize.** With `/settings/orders/features/require_authorized_payment` on (the default), placing an order calls `payment.charge` with `req.data.captured === false`. Authorize the provider payment without capturing it and return `{ success: true, transaction_id }`. Swell records the payment as authorized and not captured (`authorized: true`, `captured: false`, `status: "authorized"`) and sets it as the order's `authorized_payment_id`. A failed authorization refuses the order.
- **Capture.** A second call on the same Swell payment, with `req.data.captured === true` and the authorization's `req.data.transaction_id`. It comes right after the order is placed when `/settings/orders/features/auto_order_payment` is on (the default), and otherwise when the merchant charges the order in the dashboard. Capture the authorization and return the same `transaction_id`.
- **A provider that cannot authorize separately** charges on the authorize call and returns `{ success: true, captured: true, transaction_id }`. Swell records the payment as captured and makes no capture call.
- **One call with `captured: true`** when `require_authorized_payment` is off, for subscription orders (`subscription_id` set), and for a payment created with `POST /payments` without `captured: false`.
- One handler covers every case: `captured: false` authorizes, `captured: true` captures, and the authorize phase may never happen. Canonical handler shape: see Charge Function below — branch on `captured` and look up the existing provider payment (`req.data.transaction_id` or `req.data.intent.<provider>.id`) before creating a new one.
- **Verify:** create one test order with the default settings, then run `swell logs --type function --app=.`: two consecutive `payment.charge` invocations, `captured: false` then `captured: true`, returning the same `transaction_id`, or one invocation when the handler answered `captured: true`.

### 2. Merchant Save activates the extension, not `swell app push`

- Until the merchant opens the extension settings dialog under Settings → Payments and clicks Save, `methods.<methodId>.gateway` and `extension_app_id` are unset.
- Checkout silently filters the method out — no dispatch, no error. This is the most common cause of post-deploy "function never runs" reports.
- **Verify:** run `swell inspect extensions app.<slug>.<extId>`. If `action_owner === "merchant"`, surface `action` to the user verbatim and stop debugging the code.

## Manifest

These excerpts show extension fields. Start with the scoped manifest in `app-integrations.md` and declare permissions for the implementation's Backend operations.

Alternative payment method:

```json
{
  "type": "integration",
  "extensions": [
    { "id": "my-method", "type": "payment" }
  ]
}
```

Card gateway replacement (uses the `card` payment method slot):

```json
{
  "extensions": [
    { "id": "card", "type": "payment", "method": "card" }
  ]
}
```

A payment extension's **method id** is its `method`, else its `id`. It names the store's payment method, `methods.<method id>`, the method's billing details, `billing.<method id>`, and `context.method.id` in the extension's component. `method: "card"`, or `id: "card"` without `method`, makes the app the card gateway: the method stays `card`, with the app's gateway `app_<app id>_<extension id>`. Every other method id is a payment method of the app's own, which the merchant enables in the payment settings. An app can declare several, such as a card gateway and an Apple Pay method ("Wallets: Apple Pay and Google Pay"); each has its own functions, which name its extension `id` in `config.extension`.

Push refuses a method id Swell reserves: the built-in methods `account`, `amazon`, `paysafecard`, `paypal`, `affirm`, `sezzle`, `resolve`, `klarna`, `ideal`, `bancontact`, `google`, `apple`, `twint`, `giftcard`, `cash`, `account_credit` and `bitcoin`, and the billing fields `convesiopay`, `name`, `first_name`, `last_name`, `address1`, `address2`, `company`, `city`, `state`, `zip`, `country`, `phone`, `method`, `account_card_id`, `default`, `stripe_payment_intent`, `intent`, `tax_id`, `vat_number`, `account_card` and `instructions`. The message names the fix:

    Payment extension `<id>`: the method id `<method id>` is reserved by Swell. Give the extension its own id, such as `<app id>_<method id>`, or set `method` to `card` to be the card gateway.

Set `"subscriptions": true` on the payment extension entry when the method must be selectable for subscription carts. The BFF filters payment methods on carts with `subscription_delivery: true` and only retains app-extension methods whose deployed `swell.json` entry sets this flag. Without it, the method is silently absent from the storefront for any subscription cart even though the extension is otherwise installed and configured. Omit it for one-time-only methods.

## Native Binding & Merchant Activation

Until the merchant opens the extension settings dialog and clicks Save, `methods.<methodId>.gateway` and `extension_app_id` are unset and checkout silently filters the method out. `swell app push` does not perform this step.

| Variant | Method id | Native record | Gateway record |
|---------|-----------|---------------|----------------|
| Card gateway (method id `card`) | `card` | `/settings/payments/methods/card` | `/settings/payments/gateways/app_<appId>_<extId>` (created on Save) |
| Alt method (any other method id) | `<method id>` (`method`, else `id`) | `/settings/payments/methods/<method id>` | `/settings/payments/gateways/app_<appId>_<extId>` (created on Save) |

Merchant UI sequence (code-only agents cannot perform this; surface to the user):

1. Install the app in the store (test or live).
2. Open Settings → Payments. The extension appears as a row under the alt-method or card-gateway list. A method id another installed app already uses shows "Used by <App>", with no Enable: that app keeps the method.
3. Open the extension's settings dialog (or, for a card gateway, select the app from the gateway dropdown for the `card` method) and click **Save**. This writes `methods.<methodId>.gateway = "app_<appId>_<extId>"`, `extension_app_id`, `extension_config_id`, `activated = true`, `enabled = true`, and creates the `/settings/payments/gateways/app_<appId>_<extId>` record — alt methods and card gateways alike. Without the gateway record checkout never instantiates the component (it filters methods on both `extension_app_id` and `gateway`) and `props.payment.createIntent()` fails with `Payment gateway 'app_..._...' is not defined`.
4. Confirm the method is enabled and Save the page so it renders in checkout. The alt-method dialog already sets `enabled: true` on Save.

Verify with `swell inspect extensions app.<slug>.<extId>` — it checks `extension_app_id` and `extension_config_id` on the method and on the gateway record, and the method's `gateway = app_<appId>_<extId>`. It reports `app id mismatch` or `id mismatch` when the method, or a card gateway's gateway record, names another app or extension. An alt method whose `gateway` names another gateway, or whose gateway record is missing or names another app or extension, is `gateway missing`. A card gateway without its gateway record, or whose `card` method's `gateway` names another gateway, is `not activated`. `settings unavailable` means the store's payment settings could not be read. When `action_owner === "merchant"`, surface `action` verbatim and stop debugging.

**`enabled` is checkout-list visibility**, as for a native payment method: a method with `enabled: false` and `extension_app_id` set is not listed in checkout and still dispatches for a payment made with it.

## Hook Function Contracts

Each payment event is a synchronous platform hook. The platform merges **every** top-level key your handler returns into the payment payload — undeclared keys included — so return only the contract fields and never spread a raw provider response into the return value. Declare `model.fields` listing exactly those keys: it is not enforced today (the platform carries a standing TODO to reject undeclared keys) but it documents intent and is forward-compatible.

| Function | Event | Phase rule | model.fields | req.data carries | Return success | Return failure |
|----------|-------|-----------|--------------|------------------|----------------|----------------|
| Intent | `after:payment.create_intent` | `after` only — `before:` rejected at deploy with `EventHookTypeError` | `["result", "error"]` | `account`, `intent` (the payload from `props.payment.createIntent(data)` in the component) | `{ result: { ...browserSafeData } }` | `{ error: "msg" }` |
| Get Intent | `after:payment.get_intent` | `after` only — `before:` rejected at deploy with `EventHookTypeError` | `["result", "error"]` | `account`, `intent` (the payload from `props.payment.getIntent(data)` in the component) — same shape as `create_intent` | `{ result: { ...browserSafeState } }` | `{ error: "msg" }` |
| Charge | `before:` or `after:payment.charge` | either | `["success", "error", "transaction_id", "captured"]` | `id` (the Swell payment being charged, in both phases), `amount`, `currency`, `captured`, `intent`, `transaction_id`, `<methodId>` (e.g. `req.data["my-method"]`) | `{ success: true, transaction_id }`, with `captured: true` when an authorize call charged | `{ success: false, error: { message } }` |
| Refund | `before:` or `after:payment.refund` | either | `["success", "error", "transaction_id"]` | `amount`, `currency`, `transaction_id` | `{ success: true, transaction_id }` | `{ success: false, error: { message } }` |
| Void | `before:` or `after:payment.void_charge` | either | `["error"]` | `id`, `currency`, `transaction_id`, `intent`, `<methodId>`, `$record` (the payment, with `amount`) | `{}` | `{ error: { message } }` |

`payment.void_charge` runs when an authorized, uncaptured payment is voided (`PUT /payments/<id>` with `{ void: true }`): by the merchant, when an order is canceled, or when the order owes nothing to capture. Release the provider authorization there. Swell saves the void only when the handler returns no `error`; a refused void leaves the payment authorized. Without the hook the payment is voided in Swell and the provider authorization expires on its own.

Implement `payment.get_intent` only when the provider needs in-flight intent state refreshed from the platform — typically for redirect-return recovery, where checkout reopens after the shopper bounced through a provider page and the cart's persisted intent state is stale. The component triggers it with `props.payment.getIntent(data)`, which the Swell vault routes to the hook. Skip it for fully inline flows.

Prefer explicit phases. Bare events default to `after` but the default is implicit and leaves future readers guessing. When `extension_app_id` is set, the platform skips its native handler for the method, so the extension function is authoritative regardless of phase.

Minimal Intent and Refund handlers (Charge gets its own section because of two-phase capture). One event per file — a file with two `config` exports or two default exports fails to bundle (`Multiple exports with the same name "config"`). These skeletons omit error wrapping for brevity — wrap provider calls in `try/catch` and return the failure contract shape on throws; see the Charge function below for the full pattern.

```typescript
// functions/create-intent.ts
export const config: SwellConfig = {
  extension: "my-method",
  description: "Create payment intent",
  model: { events: ["after:payment.create_intent"], fields: ["result", "error"] },
};
export default async function (req: SwellRequest) {
  // req.data.intent is the payload from props.payment.createIntent(data) in the component
  const session = await provider.createIntent(req.data.intent);
  return { result: { client_secret: session.client_secret } }; // browser-safe only
}
```

```typescript
// functions/refund.ts
export const config: SwellConfig = {
  extension: "my-method",
  description: "Refund payment",
  model: { events: ["after:payment.refund"], fields: ["success", "error", "transaction_id"] },
};
export default async function (req: SwellRequest) {
  const refund = await provider.refund(req.data.transaction_id, req.data.amount);
  return { success: true, transaction_id: refund.id };
}
```

If a request payload differs from the table, add structured logs to the function and inspect via `swell logs --type function --app=.`. Remove the noisy logs before finalizing.

## Charge Function: Auth/Capture Phases

With `require_authorized_payment` on and an order that is not a subscription order (Critical Contract #1), the order payment flow invokes `payment.charge` on one Swell payment in two phases:

1. With `req.data.captured === false`: authorize the provider payment without capturing funds. The order flow posts a payment record with `captured: false`, which triggers the charge handler.
2. With `req.data.captured === true` and `req.data.transaction_id` from phase 1: capture the authorization. The order flow (with `auto_order_payment` on) or the merchant PUTs the payment to `captured: true`; the charge trigger fires again on that `false → true` transition.

Phase 1 answered with `captured: true` records the payment as captured, and phase 2 does not happen. Otherwise the handler runs once with `req.data.captured === true`.

The canonical handler covers both cases: two-branched, and idempotent on the existing provider intent id.

```typescript
// functions/charge.ts
export const config: SwellConfig = {
  extension: "my-method",
  description: "Charge payment",
  model: {
    events: ["after:payment.charge"],
    fields: ["success", "error", "transaction_id"],
  },
};

export default async function (req: SwellRequest) {
  const { amount, currency, captured, intent, transaction_id } = req.data;
  // "stripe" = processing provider key, must match what the component stored in billing.intent
  const existingIntentId = intent?.stripe?.id || transaction_id;

  try {
    // Idempotent: never create a fresh intent on the second call.
    const providerIntent = existingIntentId
      ? await provider.retrieveIntent(existingIntentId)
      : await provider.createIntent({
          amount,
          currency,
          capture_method: captured === false ? "manual" : "automatic",
        });

    if (captured === false) {
      // Authorize phase: provider must be authorized but not yet captured.
      if (providerIntent.status !== "requires_capture") {
        throw new Error(`Payment is not authorized (status: ${providerIntent.status})`);
      }
    } else {
      // Capture phase: capture if pending, tolerate already-succeeded.
      if (providerIntent.status === "requires_capture") {
        await provider.captureIntent(providerIntent.id, { amount });
      } else if (providerIntent.status !== "succeeded") {
        throw new Error(`Payment is not capturable (status: ${providerIntent.status})`);
      }
    }
    return { success: true, transaction_id: providerIntent.id };
  } catch (error) {
    return {
      success: false,
      error: { message: error instanceof Error ? error.message : String(error) },
    };
  }
}
```

Invariants the handler must preserve:

- `captured === false` → authorize only; `captured === true` → capture.
- Always look up the existing provider intent (`req.data.intent.<provider>.id` or `req.data.transaction_id`) before creating a new one. Creating a fresh intent on the second call double-charges.
- Return the same `transaction_id` on the second call as on the first when continuing the same provider intent. The platform persists it as the payment's authoritative transaction id.
- Validate provider state per phase: on authorize, `requires_capture` is the only valid result; on capture, accept `requires_capture` (then capture) or `succeeded` (already captured) and reject anything else. Silent acceptance of unexpected statuses returns `success: true` for payments that are not actually authorized.
- Wrap provider calls in `try/catch` and convert thrown errors into `{ success: false, error: { message } }`. Uncaught throws bypass the platform return contract and surface as a generic function failure.

## Triggering the Charge Flow (CLI)

`payment.charge` fires inside the order→payment pipeline — not by calling the function endpoint or posting to `/payments` directly.

    swell api post /orders --body '{"items":[{"product_id":"<id>","quantity":1}],"billing":{"method":"<methodId>","<methodId>":{"token":"test"}},"account_id":"<id>"}'

`<methodId>` is the method id ("Manifest"): `card` for a card gateway. Billing on the order is sufficient — no account-level billing pre-setup required.

Verify: `swell logs --type function --app=.` — two `payment.charge` entries with the default order settings, `captured: false` then `captured: true` (Critical Contract #1). Zero entries means dispatch didn't reach the extension (check activation, not code).

## Checkout Component

A payment method that needs browser UI (a card form, a provider's modal) ships a **payment component**: a Preact component in the same iframe mechanism as admin field components, with a place of its own in hosted checkout. Read `components.md` for files, build limits, layout and the props they share. UI the merchant places elsewhere in the checkout, outside the method's body, is a checkout component: `checkout-components.md`. Requires `@swell/apps-sdk` 2.0.0-alpha.7 and `@swell/cli` 2.9.28. With `ui: true` in its `config` the component gets the Swell UI kit, whose elements draw the checkout's own colors, font and radius (`ui-kit.md`).

Scaffold it with the extension of `swell.json` and the place:

    swell create component <Name> --extension <extension id> --target checkout.payment.methods -y

The CLI writes the generic component template with `extension: { id }` and `targets` added to its `config`. It refuses an extension id that `swell.json` does not declare and an extension that already has a component. The rest of the file is yours; a payment component looks like this:

```tsx
import { useEffect } from "preact/hooks";
import type { PaymentComponentProps, PaymentSubmitResult } from "@swell/apps-sdk/components";

export const config = {
  description: "Checkout UI for the my-method extension",
  extension: { id: "my-method" },
  targets: [{ id: "checkout.payment.methods" }],
  ui: true,
};

export default function MyMethodPay({ context, settings, on, payment }: PaymentComponentProps) {
  // Register in an effect: its cleanup, the function `on` returns, removes the previous render's handler
  useEffect(
    () =>
      on("submit", async (): Promise<PaymentSubmitResult> => {
        const intent = await payment.createIntent<Record<string, unknown>>({
          amount: context.cart.capture_total,
          currency: context.cart.currency,
        });
        // ...open the provider's checkout with the intent and wait for the payment...
        return { billing: { intent: { stripe: { id: providerIntentId } } } };
      }),
    [on, payment, context],
  );

  return <swell-text>You will complete the payment in the next step.</swell-text>;
}
```

- The component declares its props as `PaymentComponentProps` from `@swell/apps-sdk/components`: the props of `components.md`, with a `PaymentContext` as `context`, `props.payment` and `props.cart`. Its second type parameter types the app's own cart fields: `PaymentComponentProps<never, MyCart>`.
- `extension: { id }` must be an object (`{ id: "<extension id>" }`) naming a `payment` extension declared once in `swell.json`; `targets: [{ id: "checkout.payment.methods" }]` opts the component into hosted checkout's payment methods place, and is its only checkout target: push refuses another for a component bound to an extension. One component per extension at this place. Push adds the extension `type` to the stored values (`extension: { id, type }`). Hosted checkout shows the component of the app the merchant bound to the method and whose `extension.id` is the method's extension (`extension_config_id`), with the placement settings the merchant fills in the checkout editor under Payment methods, "Inside the method" (`config.settings`, `checkout-components.md`). The functions of the extension keep `config.extension` as the plain id string; only the component's `extension` is an object.
- Push checks a component in two places, and `swell app push` prints the messages of both:
  - The CLI checks the extension and the shape of `targets`:
    - `extension "<id>" is not declared in swell.json`
    - `extension "<id>" is declared more than once in swell.json`
    - `extension "<id>" already has the component <Name>`
    - `extension must be an object with an id, like { id: "card" }`
    - `targets must be a list of objects with an id, like [{ id: "<target id>" }]`
  - The platform owns the list of targets and what each one needs. `checkout.payment.methods` needs an object `extension` of a `payment` extension; the other checkout places are in `checkout-components.md`:
    - `Unknown component target '<id>'.`, followed by the masks and places the platform accepts
    - `Target 'checkout.payment.methods' needs extension: { id } of a payment extension declared in swell.json`
- The scaffold writes `components/tsconfig.json`, adds `preact` and `@swell/apps-sdk` (types only) and extends the `typecheck` script, as for any component (`components.md`, "Files and names"); run `npm install` after.
- Components bundle for the browser. Keep provider SDKs that need secrets, Node-only APIs and secret-bearing modules out of component code. Browser-safe helpers in `components/lib/` may be imported from `functions/`; never import the other direction.

### Contract

| Part | What it is |
|------|------------|
| `context` | `{ target, cart, method, domain }`. `target` is `"checkout.payment.methods"` in Checkout V2 and absent in the classic checkout. `cart` is the shopper's cart as the checkout has it, whole (totals, items, `account`, `billing`, `shipping`, ...); the billing typed on the payment step reaches it only after `submit`, so read the phone or address being submitted from the `submit` data; `method` is `{ id, name, mode }`, `id` being the method id; `domain` is the hostname of the checkout page, a custom domain included (`components.md`, "Props"). It comes from the host page, so never trust it for money: the charge hook is the check (see Billing Persistence Contract). A cart update re-renders the component with new `context`, it does not remount |
| `settings` | The app's public settings (fields marked `"public": true`), keyed by settings config name: `settings/card.json` is `settings.card.key_id` |
| `on("submit", handler)` | The shopper pressed the order button. `handler({ billing })` receives the billing the checkout has so far and returns `{ billing }` |
| `on("redirect", handler)` | The shopper returned to checkout from a provider redirect. `handler({ params })` receives the return URL's query parameters (strings) and returns `{ billing }` |
| `payment.createIntent(data)` | Invokes the extension's `payment.create_intent` hook (through the Swell vault) and resolves with the hook's `result`; a vault request that takes over 20 seconds rejects with `Request timed out after 20 seconds` |
| `payment.getIntent(data)` | The same for `payment.get_intent`. The built-in actions are fixed: a host cannot replace them. `payment` keeps its identity across renders. In the checkout editor's preview both run as on the live checkout, for the merchant's test cart |
| `cart` | In Checkout V2, the swell-js cart methods on the checkout steps ([`checkout-components.md`, "Changing the cart"](checkout-components.md#changing-the-cart-propscart)). While this method's payment runs, a call rejects at once with "The cart can't change while the payment runs." |
| `setValidity(message)` | A message keeps the order button disabled and shows to the shopper; `null` clears it |
| `fetch`, `locale`, `readonly`, `params` | As in `components.md`. `readonly` follows the checkout's loading state (initial load and submit). In Checkout V2 `fetch` carries the checkout component token, and a route function gets the cart in `req.swellContext` (`checkout-components.md`, "Calling the app's backend"). In the classic checkout and on other pages the calls are anonymous storefront ones: treat them like public routes |

- `call` is deprecated: it offers only `createIntent` and `getIntent`; use `props.payment`.
- `createIntent` takes the account from `context.cart.account_id` and the gateway from the platform: do not pass either. `data` arrives in the hook as `req.data.intent`; send only what the hook needs (`amount`, `currency`).
- A thrown `Error` in a handler (or a rejected `props.payment` promise) shows its message to the shopper and returns the form to a usable state. Throw shopper-readable messages, for example `Payment cancelled` when the shopper closes the provider modal.
- `submit` must return `{ billing }`: with none, the shopper sees "The payment method did not respond" and no order is placed. `redirect` is the reverse: a handler that returns no `billing` is ignored, so return nothing for returns that are not the provider's (a URL with only utm parameters).
- Register handlers in `useEffect(() => on("submit", ...), [on, payment, context])`, whose cleanup removes the previous render's handler, or register once and read the latest props through a ref. Handlers run in the order registered, each after the previous one settles, until one throws: the first error answers the checkout, otherwise the last result other than `undefined` does. A handler registered again, as an effect does on a re-render, moves to the end, so keep steps that depend on each other in one handler. One removed while the event runs is skipped, and one registered meanwhile runs from the next event.
- The component sets billing only through its handler's result: return `{ billing }` and the host saves it.

### Billing Persistence Contract

The result of `submit` and `redirect` is merged into the cart's billing, and the checkout then places the order. The method's details go under its method id ("Manifest"): `billing.card` for a card gateway, `billing.<method id>` for the app's own method. For `id: "my-method"`:

```typescript
return {
  billing: {
    "my-method": { token: providerPaymentMethodId }, // hyphenated id must be quoted
    intent: { stripe: { id: providerIntentId } },
  },
};
```

You do not return `billing.method`: the checkout already set it to the selected method. Return only what the charge needs. The backend payment hook receives method-specific billing under `req.data[methodId]` (e.g. `req.data["my-method"]`), so a token stored under the wrong method id is never found by the charge function. The `billing.intent` key is the **processing provider** that generates the intent, not the extension id. In this example the extension is `my-method` but the intent key is `stripe` because Stripe is the payment processor. When your extension calls its own provider directly, extension and processor coincide and the key equals the extension id. The charge function reads the same key: `req.data.intent?.stripe?.id`. A mismatch between what the component returns and what the function reads yields `undefined` with no deploy-time or runtime error. Store only browser-safe identifiers; never return secret keys or raw provider responses.

**The browser writes billing.** `billing.intent.<provider>.id`, `billing.<methodId>.token` and every other billing field reach the cart through the public checkout API, and a shopper can write any value there. The `payment.charge` hook is the only trusted check: verify there that the provider payment's amount, currency and method match the order, and that it belongs to this payment. `req.data.id` is the Swell payment being charged in both phases (`captured: false` and `captured: true`). Do not rely on `create_intent` for this: the intent can be created with other values than the order's.

A card gateway that saves cards binds and finalizes on the server:

- **The capture is the claim.** The authorize phase checks the shopper's authorization (status, method, amount, currency, owner) and writes nothing. The capture phase captures it and, only after the capture succeeded, writes this Swell payment's id into the provider payment's metadata (for example `swell_payment_id`). The capture is the provider's only atomic step, so of two Swell payments racing on one authorization exactly one wins, and the other never succeeds without money.
- **A saved card is the fallback.** The checkout saves the card as a recurring token in `billing.card.token`. When the shopper's authorization cannot be used (expired, released, owned by another Swell payment, mismatched, or a capture the provider definitely refused) or there is none (subscription renewal, admin charge), the charge creates a payment on the saved token for the order's amount and currency, bound to this Swell payment at creation (in its metadata, and in a provider reference the charge can look up, so a retry reuses that payment instead of charging again). A capture error that is not a definite refusal (network, 5xx) fails without charging the token.
- **Fail closed on a captured payment with no owner.** A captured payment bound to this Swell payment is a retry: return the same `transaction_id` and charge nothing. A captured payment with no owner may be this payment's own capture whose record was lost, so the charge fails ("contact support") and never charges the card again. A payment bound to another Swell payment is never used.
- **Subscriptions** work through the card token: with `"subscriptions": true` on the extension, a renewal reaches the charge with no shopper authorization and the saved card under `req.data.card`, and takes the saved-card path.
- **Slow charges finish asynchronously.** `payment.charge` is cut off after 10 seconds, and `hook_timeout` cannot be raised on the standard `payments` model. When the provider takes longer (a saved-card debit, a delayed or notified debit), return `{ async: true }` with no `success`: the Swell payment stays `pending`. Finish the charge in a workflow (`references/functions-workflows.md`) and record the result with `PUT /payments/{id}` (`success`, `transaction_id`, and `captured: true` only when the payment asked for the capture). `success` can be set once; `charge` fires again only when `captured` goes from `false` to `true`, so never send `captured: true` for a payment stored with `captured: false`. Keep a scheduled sweep for runs that died, matching provider payments by their Swell payment reference.

### Intent Request

`props.payment.createIntent(data)` is not the raw `swell.payment.createIntent` API: pass the browser intent payload directly.

```typescript
const { client_secret } = await payment.createIntent<{ client_secret: string }>({
  amount: toSubunits(context.cart.capture_total, context.cart.currency),
  currency: context.cart.currency,
});
```

The function receives this under `req.data.intent` and answers with `{ result }`, which `createIntent` resolves with, or `{ error }`, which makes it reject. Do not include secret keys, non-public settings, raw provider responses, or full cart/account objects.

### Lifecycle and Rendering

1. Hosted checkout mounts the place `checkout.payment.methods` into the body of an app's method, and of the components the platform returns it mounts the one of the method's app whose `extension.id` is the method's extension (`extension_config_id`). A method without a component submits as before. In Checkout V2 every app method's component loads with the payment step and stays loaded while another method is chosen. The classic checkout mounts the selected method's component, and switching methods unmounts the frame. The checkout editor's preview mounts it as Checkout V2 does, on the merchant's test cart, and its payments run as on the live checkout (`checkout-components.md`, "In the editor's preview").
2. **A component that renders nothing hides its method** in Checkout V2: while it returns `null`, the method leaves the list of methods and the methods the payment step names before it opens, and it comes back when the component renders again. While the chosen method is hidden, the first shown method stands in. Render nothing when the shopper can't pay with the method, such as Apple Pay in a browser without it. The classic checkout lists every method.
3. An app method pays through its component only while payment is collected (`capture_total > 0`, or a payment is required); otherwise the method has no component and submits as before. The submit button is disabled while checkout is loading, until the component has started, and while it reports a validity message or an error. A component that fails to start shows its error and keeps that method's submit disabled; the shopper can switch to another method, except while checkout is loading, when the method options of an app method are locked.
4. The frame is its own document: load a provider's script with a `<script>` element in the component, once per frame, and mount third-party widgets into your own ref.
5. **A provider modal covers the page by itself.** Provider modals are fixed full-screen elements; when one appears the frame turns into a viewport overlay, whatever the component renders, and goes back when it closes. What the component renders is what the shopper sees in the methods list before the modal opens. If the provider's modal lets the shopper retry after a failed attempt, do not reject `submit` on a failure: keep the last error and settle only on success, or when the shopper closes the modal (reject with the last error, or `Payment cancelled`).
6. In `submit`, validate and run the provider UI first, then `props.payment.createIntent(data)` if the provider needs a server-created order or session, and return the billing.
7. If the provider can redirect away from checkout, handle `redirect` too: read `params`, verify the provider's status (`props.payment.getIntent(params)` is the browser trigger for the `payment.get_intent` hook), return `{ billing }`, and throw a shopper-readable error on failure. Redirect handlers must be idempotent: shoppers reload return URLs. Public keys may come from app settings; secret keys stay in functions.

Server-side capture, authorization validation and refunds belong in extension functions, not the component.

Merchant storefronts and other pages render the same component with `@swell/apps-sdk/components`; they pass the cart in `context` and call `emit` themselves:

```ts
const components = createComponents({ storeId, publicKey });
const handle = components.mount("#pay", { app: "<app id>", component: "MyMethodPay", context: { cart } });
await handle.ready;
const { billing } = await handle.emit("submit", { billing: cart.billing });
```

`createIntent` and `getIntent` work there too (vault `https://vault.schema.io`, `vaultUrl` option to change it); the host then saves the returned billing itself. Hosted checkout mounts by place: `mount(el, { target: "checkout.payment.methods", select: (c) => c.app === method.extension_app_id && c.extension?.id === (method.extension_config_id || method.id), context: { cart, method } })` returns a handle whose `emit` resolves with an array, one result per component that handled the event.

### Wallets: Apple Pay and Google Pay

A provider's wallet is a payment method of its own, next to the app's card gateway: a payment extension with its own method id, functions and component.

```json
{
  "extensions": [
    { "id": "card", "type": "payment", "method": "card" },
    { "id": "adyen_apple_pay", "type": "payment", "name": "Apple Pay" }
  ]
}
```

- **Apple Pay** checks the domain of the page the shopper is on, also from inside the component's frame. Put the provider's domain association file at `.well-known/apple-developer-merchantid-domain-association` in the app root, which the store's domains serve (`app-integrations.md`, ".well-known files"), and the merchant registers the store's domains with the provider. The component creates the Apple Pay session for `context.domain`, and renders nothing when the browser can't pay with Apple Pay, which hides the method ("Lifecycle and Rendering"):

  ```tsx
  // With Adyen Web: the session is for the checkout page's domain, not the frame's
  const applePay = new ApplePay(checkout, { domainName: context.domain /* , amount, configuration, ... */ });
  applePay.isAvailable().then(() => setAvailable(true), () => setAvailable(false));
  // ...
  if (!available) return null;
  ```

- **Google Pay** needs no file: the frame allows `payment`, and the merchant adds the store's domains in the provider's dashboard.

## Verification & Common Mistakes

Verify in order:

1. `npm run typecheck` passes (including component files when configured).
2. `swell app push` succeeds.
3. `swell inspect functions --app=.` shows the payment functions with the expected `extension` and events.
4. `swell inspect extensions app.<slug>.<extId>` reports `status: "activated"`. If the method must be selectable for subscription carts, the deployed `swell.json` entry has `"subscriptions": true`.
5. The checkout component frame loads: `swell inspect extensions app.<slug>.<extId>` lists the component among the extension's bound components, and in hosted checkout the selected method shows its content and the order button enables.
6. `props.payment.createIntent(data)` resolves with browser-safe provider data.
7. `submit` returns billing with the method's token under `billing.<methodId>` and the provider intent id under `billing.intent.<provider>.id`; the order's billing carries them.
8. Creating an order with the default order settings invokes `payment.charge` twice (`captured: false` then `captured: true`, same `transaction_id` both times), or once when the handler answered `captured: true`. Every call returns `success: true`, or `{ async: true }` for a charge the extension finishes later, which then records `success` on the payment.
9. Refunding invokes `payment.refund` and returns `success: true` with a refund `transaction_id`.
10. Voiding an authorized payment invokes `payment.void_charge` when the extension implements it, and the provider authorization is released.
11. `swell logs --type function --app=.` shows the expected invocations and no hidden provider errors.

Common mistakes:

- Treating `payment.charge` as an async notification instead of a synchronous platform hook (Critical Contract #1).
- Forgetting `config.extension` — the function misses extension-scoped dispatch.
- Returning raw provider errors or large provider objects instead of the platform return contract.
- Reading secret settings in the checkout component.
- No `targets` in the component, or `extension` that is not an object: hosted checkout renders nothing for it.
- Registering `submit` on every render without the effect cleanup: every registered handler runs, so the provider opens once per render.
- Assuming deploy alone proves the native payment flow selected the extension (Critical Contract #2).
