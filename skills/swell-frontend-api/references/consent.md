# Consent for ad attribution

When the merchant enables ad attribution, the storefront reports the shopper's consent through `swell.consent.set()` (swell-js 5.9.4+). Swell uses it to decide which visit and ad signals to record.

## Where Swell captures

| Capture path | When a tagged landing is recorded |
| --- | --- |
| Swell serves the landing | Swell captures purchase links and visits to an app storefront's `swell.store` address. The storefront's own custom domain currently lacks landing capture. |
| Browser SDK on a headless storefront | On a custom domain, swell-js 5.11.0+ reports the landing when initialized in the browser with the store's own `swell.store` API address. A `url` pointing at the storefront's proxy prevents direct capture. |
| Neither path | No new visit is recorded. This includes V1 storefronts and Proxima (Liquid) themes. Hosted checkout can still recover an earlier visit linked to the cart. |

- **A visit starts with a recognized click id or UTM tag** (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`). A referrer or an ad cookie alone starts none.
- **The merchant's setting decides what happens before the shopper answers.** "By region": in the United States capture runs until the shopper opts out, and elsewhere, or when the country is unknown, it waits for an opt-in. "Opt-in everywhere": every shopper must opt in, and until then Swell stores no visit. Read `rule` from the call's answer instead of working the region out.

## `swell.consent.set()`

```js
// In the browser, map the banner's explicit answers to the Swell keys below.
// For example, a shopper who only declined marketing gives { marketing: false }.
await swell.consent.set(choices);
```

| Purpose | Allows | When withdrawn |
| --- | --- | --- |
| `analytics` | Visits: landing page, referrer, UTM tags | Swell clears the visitor's stored visits |
| `marketing` | Click id values, ad cookies and the checkout device | Swell clears the stored click ids and cookies |
| `sale_of_data` | Sharing the purchase with the ad platform without restriction | Ads apps send the platform's restricted-processing option |

- **Browser only.** On a server the call rejects, so it can't run in a server action or a route handler.
- **On every page load, send all explicit choices the banner has saved.** Send changes when the shopper makes them. Omit unanswered purposes and skip the call if there are no answers.
- **Send the choice on the landing page**, even if it was sent on a previous page. The call includes the URL this document loaded with.
- **It resolves with the consent Swell holds**: `{ analytics, marketing, sale_of_data, gpc, rule, effective }`, with camelCase keys on a `useCamelCase` client. `effective` is each purpose after the rule: an answer wins, and an unanswered purpose is allowed under `rule: 'opt_out'` and denied under `'opt_in'`. An unanswered `sale_of_data` is also allowed when `marketing` is, and Global Privacy Control (`Sec-GPC: 1`) always turns it off.
- **It doesn't control the ad pixels.** They follow the merchant's consent tool: never load or block a pixel from what the call resolves with.
- **An order keeps the consent it was placed with.** A later change affects future orders.

## The `swell-visitor` cookie

Swell sets `swell-visitor` on the storefront's domain, for 90 days, when it starts recording a shopper: on the shopper's first answer, a decline too, also on an untagged page, or on a tagged landing that the rule lets Swell record. swell-js sends it as the `X-Visitor` header, which links the cart to the visit.

- **After a full decline the record keeps only the answer**: no visit, click ids or ad cookies. The shopper's orders carry its visitor id and the consent, with no device.
- **Leave it alone**: don't delete it, rewrite it or make it `HttpOnly`.
- **A server client's cookie adapter must return it**, so that carts built on the server are linked too. An adapter that answers only for `swell-session` loses the shopper's attribution.

## What the storefront can read

Nothing. Frontend API responses and hosted checkout never include `attribution` or `channel`: they are for apps on the Backend API, in the `swell-backend-api` skill's `references/orders-payments.md`.
