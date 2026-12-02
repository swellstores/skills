# Consent for ad attribution

On a store with ad attribution turned on, Swell records how a shopper arrived (click ids such as `gclid` or `fbclid`, UTM tags, the landing page and the referrer) and writes it to the order with the shopper's consent, so that an ads app can report the purchase. The storefront's part is one call: the consent banner passes the shopper's answer to `swell.consent.set()`. Needs swell-js 5.9.4, or 5.11.0 on a storefront Swell doesn't serve.

## Where Swell captures

| Storefront | Tagged landings |
| --- | --- |
| A storefront app at its `swell.store` address, and purchase links | Captured by Swell as it serves the page |
| A headless storefront on its own host | Reported from the browser by swell-js 5.11.0 or later, when the client is created |
| A custom domain that doesn't pass through Swell | Not captured. Hosted checkout still carries a visit captured elsewhere |
| Proxima (Liquid) themes and V1 storefronts | Not captured |

- **A visit starts only with a click id or a `utm_*` tag in the landing URL.** A referrer or an ad cookie alone starts none.
- **A headless client must call the store's own `swell.store` address.** With a `url` option that points at the storefront's own server, nothing is recorded: Swell would see the server's IP address and country in place of the shopper's.
- **The merchant's setting decides what happens before the shopper answers.** "By region": in the United States capture runs until the shopper opts out, and elsewhere, or when the country is unknown, it waits for an opt-in. "Opt-in everywhere": every shopper must opt in, and until then Swell stores no visit and sets no cookie. Read `rule` from the call's answer instead of working the region out.

## `swell.consent.set()`

```js
// From the consent tool's callback, in the browser
await swell.consent.set({ analytics: true, marketing: true, sale_of_data: true });
```

| Purpose | Allows | When withdrawn |
| --- | --- | --- |
| `analytics` | Visits: landing page, referrer, UTM tags | Swell clears the visitor's stored visits |
| `marketing` | Click id values, ad cookies and the checkout device | Swell clears the stored click ids and cookies |
| `sale_of_data` | Sharing the purchase with the ad platform without restriction | Ads apps send the platform's restricted-processing option |

- **Browser only.** On a server the call rejects, so it can't run in a server action or a route handler.
- **Call it when the consent tool reports the shopper's choice**, a stored choice on page load included, and only when it differs from the last one sent. Purposes left out keep their answer. Send nothing for a default the shopper hasn't chosen: it would be recorded as their answer.
- **Call it on the landing page.** The call sends the URL the document loaded with, so a shopper who opts in there still has that visit recorded. On a multi-page site, an opt-in shopper who answers on a later page loses the click.
- **It resolves with the consent Swell holds**: `{ analytics, marketing, sale_of_data, gpc, rule, effective }`, with camelCase keys on a `useCamelCase` client. `effective` is each purpose after the rule: an answer wins, and an unanswered purpose is allowed under `rule: 'opt_out'` and denied under `'opt_in'`. An unanswered `sale_of_data` is also allowed when `marketing` is, and Global Privacy Control (`Sec-GPC: 1`) always turns it off.
- **It doesn't control the ad pixels.** They follow the merchant's consent tool: never load or block a pixel from what the call resolves with.
- **An order keeps the consent it was placed with.** A later change affects future orders.

## The `swell-visitor` cookie

Swell sets `swell-visitor` on the storefront's domain, for 90 days, when it starts recording a shopper. swell-js sends it as the `X-Visitor` header, which links the cart to the visit.

- **Leave it alone**: don't delete it, rewrite it or make it `HttpOnly`.
- **A server client's cookie adapter must return it**, so that carts built on the server are linked too. An adapter that answers only for `swell-session` loses the shopper's attribution.

## What the storefront can read

Nothing. Frontend API responses and hosted checkout never include `attribution` or `channel`: they are for apps on the Backend API, in the `swell-backend-api` skill's `references/orders-payments.md`.
