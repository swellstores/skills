# Storefront frontend

The store's own site, written in code: the `frontend/` of a `storefront` app. Swell serves it at the storefront's address, with managed hosting by default or self-hosting in the developer's Cloudflare account. Read `references/frontend.md` first — the scaffold, the connection to Swell, `/app-api` endpoints, local development, deployment and hosting choices are the same for every frontend. This reference covers what is specific to a storefront.

## Check that this is the right kind of storefront

| Situation | Where it belongs |
| --- | --- |
| A storefront written in code, installed as a Swell app, with managed hosting or Cloudflare self-hosting | A `storefront` app with a frontend — this reference |
| A theme for Wave or Proxima, `swell theme *` commands, editing a theme in a storefront app's editor | Theme authoring — the `swell-themes` skill |
| An app's blocks, data, forms or pages on a Wave storefront | Storefront extensions — the `swell-storefront-extensions` skill |
| An independent storefront connecting directly to the API, without Swell's app lifecycle and supplied context, on Cloudflare or elsewhere | The `swell-frontend-api` skill |
| Pages for store users inside the dashboard | An `admin` or `integration` app — `references/frontend-dashboard.md` |

**There is no visual editor.** The dashboard's theme editor works on themes. In a code-based storefront, layout and content change in code and ship with a push.

**Template.** Use `swell-vinext`. Product and category pages render on the server, so they arrive complete for shoppers and search engines, and the same server code can read the shopper's cart. `swell-react` renders in the browser only and is meant for dashboard apps.

## Set up

```bash
swell create app <id> -t storefront --frontend swell-vinext -y
```

The scaffold sets `type: "storefront"` and `frontend.hosting: "managed"`. Configure `permissions` for the Backend operations the app actually uses before deployment — see `references/permissions.md`, including the case where no scopes are needed. The scaffold's `all` grants full store access; using only the Storefront client does not remove those Backend credentials.

The scaffold also writes `"storefront": { "context": "summary" }`. Before each request of a shopper who has a cart or is logged in, Swell reads that shopper's account and cart and passes them to the app in the `Swell-Storefront-Context` request header, and the page waits for those reads. With `summary` they are light: the account's id, email, names and group, and the cart's id and item count. Without it Swell reads the whole account and the whole cart with its products and promotions on every request. The scaffold's code does not use the header; `getStorefront()` reads the cart or the account where a page needs them. Keep the line. To go back to the whole account and cart, push `"storefront": {}`: deleting the key leaves the earlier value on the app. The setting belongs to the app version, so a storefront on an earlier version keeps that version's value.

Run `swell app push` once before the first preview: it installs the app in the test environment, Swell creates a storefront for it, and the push prints the storefront's address with `--preview` after the storefront id. The same storefront answers with and without that suffix. The scaffold's demo page is what goes up; that is fine in the test environment.

The scaffold's README and demo page are written for every app type. Their `--store-user` advice does not apply here: the flag is refused for storefront apps.

## The storefront

A storefront is a record in the store: it has a name and an address, and it is served by one app at one version. The app is the code; the storefront is where that code is live.

- **Created for you.** Installing a `storefront` app creates its first storefront in that environment. The merchant can add more storefronts on the same app from the Storefronts page of the dashboard.
- **Per environment.** The storefront that `swell app push` updates lives in the test environment. The live environment gets its own when a version of the app is installed there — see `references/app-publishing.md`.
- **Its address.** In the test environment a storefront answers at `https://<storeId>--<storefrontId>.swell.store`. In the live environment the store's primary storefront answers at `https://<storeId>.swell.store` and on the merchant's domain, and any other storefront at an address with its own id. Which storefront is primary and which domain it uses are the merchant's settings in the dashboard, not something the app declares.
- **Give people the storefront's address.** The same build also answers at the app address every frontend has, `https://<storeId>--<installedAppId>--app.swell.store`, but that is not the storefront: domains, the primary setting and the storefront's version do not apply there. The dashboard lists the storefront under Storefronts.
- **It follows the installed version.** A storefront serves the version of the app installed in its environment, unless the merchant selects another version for that storefront in the dashboard.
- **Link to pages by path.** The same build serves every storefront on the app, in every environment and on any domain. Use relative links, and when an absolute address is needed take it from `request.url` in a route handler (the `Host` header is not passed on); never hardcode a storefront address. `context.storefrontId` says which storefront a request is for.

## Who is viewing

Every request to the storefront comes from a shopper: a visitor, or a customer once they log in. At the storefront's address `context.storeUser` is `null`, and `requireStoreUser` has no place in a storefront. Custom frontend pages requiring a store-user identity belong in an `admin` app. This does not require a separate frontend for native merchant lists, forms or actions; use the content-model building blocks described in the entry page.

- **The session is a cookie that both clients share.** `getStorefront()` on the server and `useSwell()` in the browser read and write the same session, so a cart filled in the browser is the cart the server reads on the next request.
- **A page render can read the session but cannot save it.** A shopper's first page arrives without a session cookie. The session Swell starts for that render is not kept; the one that lasts is started by the browser client's first call, or by a route handler or server action. So: read on the server, change in the browser.
- **Changes go in event handlers and effects** with `useSwell()` — add to cart, update quantities, log in, log out — or in a route handler or server action, which can save cookies. Never change the cart or the account while rendering.
- **Find out who the customer is from the session, never from request parameters.** On the server, `(await getStorefront()).account.get()` returns the logged-in customer or `null`. An account id in a path, query or body is input anyone can type.
- **A customer's own data comes from the Storefront client too.** Their account, addresses, orders and subscriptions are read through the same session, which is what limits them to that customer. A customer-only page is a server component that reads the account first and redirects a visitor to the login page.
- **The Backend client is the app, not the shopper.** It returns the same data to everyone, and every storefront page is public, so whatever it reads for a page can reach every visitor. Read a customer's data with it only when the Storefront client cannot do the work, after establishing the customer from the session and narrowing the query to their own records.
- **Writes go in POST/PUT/DELETE handlers or server actions.** Swell withholds the shopper's session on a request from another origin unless it is a `GET`, `HEAD` or `OPTIONS`, so another site cannot write as the shopper. It does not protect a `GET` that changes data.
- **Nothing is shared between shoppers.** Pages render on each request. Managed hosting sends pages and endpoints with `Cache-Control: private, no-store`; on Cloudflare self-hosting the app sets the appropriate headers, as described in `references/frontend.md`. Keep server state inside the request as well: no module-level client, cart or account.

## Adapt the starter

The scaffold's home page is a demonstration of three patterns. A storefront keeps the helpers, copies from two of the patterns and deletes the demonstration:

| Scaffold file | In a storefront |
| --- | --- |
| `lib/swell.ts` | Keep the connection helpers: `getStorefront()`, `getPublicConfig()` and `getBackend()`. On self-hosting, apply the verification options in `references/frontend.md`; `requireStoreUser` stays unused |
| `app/layout.tsx`, `components/swell-provider.tsx` | Keep. Set the site's own `metadata`; add the header, footer and cart indicator here |
| `components/swell-image.tsx` | Keep for product and content images |
| `components/catalog-card.tsx` | The pattern for every server read — product lists, product pages, categories, content. Copy from it, then delete it |
| `components/cart-card.tsx` | The pattern for every browser change — cart, account forms — including how a refused change is returned. Copy from it, then delete it |
| `components/store-user-card.tsx`, `components/card.tsx`, `app/app-api/hello/route.ts` | Delete: dashboard patterns and demo parts |
| `app/page.tsx` | Replace with the storefront's home page |

- **Pages are App Router routes**: `app/products/[slug]/page.tsx`, `app/categories/[slug]/page.tsx`. Read the record in the server component with `getStorefront()`.
- **Nothing found is empty, not an error.** A product that does not exist, the account of a visitor who is not logged in, and the cart of a shopper who has not added anything all come back as `null`, and a missing product sometimes as an empty string: test for truth, not against `null`. For a missing record call `notFound()` from `next/navigation`.
- **One browser client, one cart.** `useSwell()` returns the client that `SwellProvider` created. Hold the cart in one client context inside that provider: read it once with `cart.get()` in an effect, and replace it with the cart each change returns. The header count, the add-to-cart button and the cart page are all views of that context, so the count updates without a reload.
- **Account pages are the storefront's to build.** Login, sign-up and password recovery are forms on the account methods of the browser client. After a login or logout, reload the page so server-rendered parts and the cart context read the new session.
- **Checkout is Swell's.** Send the shopper to the cart's `checkout_url`; do not build payment forms into the storefront unless the task asks for a custom checkout.
- **Swell owns some paths**, `/checkout/` among them; the list is in `references/frontend.md`. Put the storefront's own endpoints under `/app-api` and choose other names for pages.
- **Commerce operations are not documented here.** Which methods exist, what they take, what a cart, product or order contains, pricing, variants, accounts, subscriptions and localization are covered by the `swell-frontend-api` skill; this reference only places those calls on the right side of the server/browser line.

## Ad attribution

On a store with ad attribution turned on, Swell records tagged landings on the storefront's `swell.store` address by itself. The storefront adds one thing, the consent banner's call: the `swell-frontend-api` skill, `references/consent.md`.

- **Call `consent.set()` on the browser client**, `useSwell()`, from the consent tool's callback in a client component. It rejects on the server, so not from a server action or a route handler.
- **Keep the scaffold's cookie wiring.** Swell's `swell-visitor` cookie links the cart to the visit, and `getStorefront()` passes it on from the request's cookies. An adapter that returns only `swell-session` loses the attribution of carts built on the server.

## Preview and verify

```bash
swell app dev     # from the app root: preview through Swell, as a visitor
swell app push    # build and deploy to the test environment
```

`swell app dev` serves the local frontend at `https://<storeId>--<storefrontId>--local.swell.store`, connected to the app's storefront in the test environment. `--store-user` is refused for storefront apps. When the app runs more than one storefront, pick one with `--storefront-id <id>` or `--storefront-select`.

Check each of these before calling a storefront page done:

1. `swell app dev`, in a private browser window: the page renders on a first visit, with no session cookie yet.
2. Add a product to the cart: the header count changes without a reload and is the same after one.
3. Open a customer-only page as a visitor: it sends you to the login page. Log in as a customer: it shows that customer's data. Log out: it sends you to the login page again.
4. Open a product address that does not exist: the not-found page, not an error page.
5. `swell app push`, then open the storefront's address and repeat 1–4 against the deployed build.
