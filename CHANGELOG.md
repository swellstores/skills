# Changelog

All notable changes to this marketplace are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versioning follows [SemVer](https://semver.org/).

## [Unreleased]

### Added
- `swell-app`: a payment method's own Pay button, in `references/payment-extensions.md`, "A method's own Pay button". A provider's window, such as a wallet's sheet, a popup or a passkey prompt, opens only from a click in the component's own frame, so a payment extension's component can stand in the place `checkout.payment.button` (`swell create component <Name> --extension <id> --target checkout.payment.button -y`). In Checkout V2 it loads with the payment step for every app method; while its method is chosen it stands in place of the checkout's Pay button, which shows disabled until it has started, and its error or validity message shows under it. "Lifecycle and Rendering": a method's component that renders nothing, in either place, hides the method, and without a button component the checkout's Pay button works as before. `cart.submitOrder({ billing })` runs Pay as a press of the button does (an unfinished step, field errors, account and billing saved, taxes and promotions recalculated, shipping rates checked), rejects with "The total changed. Check it and pay again." when the amount due differs from the cart the component last rendered with, merges `billing` as a `submit` result is, places the order and resolves with it, or rejects with the checkout's or the order's message; only the chosen method's button can call it, one call at a time. `context.label` is the text of the checkout's Pay button, and `<swell-button size="large" loading={busy} disabled={readonly}>{context.label}</swell-button>` looks like it. A return from the provider's page goes to the button component. A method can have a component in each place, one in its option and one as its own Pay button, which needs `@swell/cli` 2.9.60. The checkout editor lists it under Payment methods, and the classic checkout leaves such methods out. `checkout-components.md` adds the place to its list and its placement rules, `components.md` the props, `shipping-extensions.md` the platform's new message for a bound component at another place, and `props.cart` holds the cart methods the host offers. The button's click handler asks `checkout.validate()` before the provider's window opens: it runs the checks a press of Pay runs before the server (an unfinished step opens, field errors show, a method not started, a component holding the step, an order being placed), shows them as Pay does, sends no request and resolves `true` or `false`; the server's checks stay in `cart.submitOrder`. Needs `@swell/apps-sdk` 2.2.9 and `@swell/app-types` 1.5.5.

### Changed
- `swell-app`: "Wallets: Apple Pay and Google Pay" in `references/payment-extensions.md`. A wallet method has one component, in `checkout.payment.button`: it renders nothing where the browser can't pay with the wallet, renders the provider's own button, opens the sheet on its click (Apple Pay's session for `context.domain`, Adyen Web's `domainName`) and places the order with `cart.submitOrder`. It asks `checkout.validate()` in the provider's click hook, renders a container of the button's height once the wallet can pay, and needs the checkout over HTTPS. Stripe's Express Checkout Element works in the component's frame, with the whole flow from click to `cart.submitOrder` and Apple Pay's needs there (Safari 17, the store's and the frame's domains registered in Stripe). The `.well-known` domain association file and the method id rules stay.

## [0.13.2] - 2026-12-16

### Changed
- `swell-themes`: from the coding-agent end-to-end test of 2026-12-16. "Starting new" counts active products (`where[active]=true`) and, when the store's products don't match what the user sells, says so in one line instead of changing the catalog. `wave.md`: a `style` object's only spread is `...sectionColours(…)`, and a background alone turns `sectionColours`' text and accent black or white (pass `text_colour` and `accent_colour`); the core types list adds the `service_booking` and `video` sections and the `video` block.
- `swell-themes`: Store access, not theme settings, decides who sees the store or its prices. `capabilities.md`'s "Wholesale or members-only prices" row points to Store access and `site.prices_hidden`; `wave.md`'s theme settings no longer teach `shopper_unless` and `prices_hidden`, which Wave still honors in older themes but a new theme must not declare.

## [0.13.1] - 2026-12-16

### Added
- `swell-storefront-extensions`: `show_heading`, in `references/embeds.md`. A block that draws its own heading declares a boolean prop `show_heading` (default `true`); when it's `false` the block draws no visible heading and keeps its name as the accessible label, so a theme that places it under a heading of its own doesn't show two. The theme color properties follow the colors where the block sits.
- `swell-themes`: an app block inside your own section, in `references/wave.md`, "Required apps". Pass `show_heading: false` under your section's own heading. A section or card with colors of its own sets the ui-kit color tokens inline (`--uk-color-bg`, `--uk-color-surface`, `--uk-color-ink`, `--uk-color-heading`, `--uk-color-text-muted`, `--uk-color-line`, `--uk-color-outline`, and the accent pair if the buttons change) and paints with them, so app blocks and ui-kit parts inside match and stay readable.

## [0.13.0] - 2026-12-16

### Added
- `swell-themes`: starting new, in `SKILL.md`, "Starting new: ask first". With no site to copy, ask once what the store sells and how it should look, and decide the build yourself. A store with no products (`swell api get '/products?limit=1'`, `--live` for a live storefront) is offered a few sample products in two or three categories, added only if the user agrees, tagged `sample` and without photos unless given; a store with products never gets samples.
- `swell-themes`: the storefront's environment, in `references/wave.md`, "Required apps". `swell app search` and `swell app install` read live unless given `-e test`: take the environment from the Wave prompt ("in my store's test environment") or `environment_id` in `swell api get '/:storefronts/<id>'`. Search the App Store one need at a time; an app that only shares a word with the search isn't a match.
- `swell-app`: `.well-known` files, in `references/app-integrations.md`, ".well-known files". Files under `.well-known/` in the app root are pushed with the app's version and served at `/.well-known/<path>` on the store's domains, custom domains and each environment's hosts included, for the apps installed there, and on the app's address for that app alone. Swell's own paths answer first, then the built-in Apple Pay file while the store's Apple Pay gateway is Stripe or Braintree, then the earliest installed app that has the file, else 404; the response carries the stored content type, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: sandbox` and `Cache-Control: no-cache`. The app's page in the dashboard says "`.well-known/<path>` is served by <name>" when another app's file or the built-in one answers in place of its own. Push refuses the reserved paths (`oauth-authorization-server`, `openid-configuration`, `oauth-protected-resource` and under it, `openai-apps-challenge`, under `acme-challenge/`, `pki-validation/` and `cf-custom-hostname-challenge/`) and files over 100 KB. `frontend.md`: a frontend serves no `.well-known` files, and push warns about `frontend/public/.well-known`. `SKILL.md` lists the folder under "Assets, .well-known and tests". Needs `@swell/cli` 2.9.57.
- `swell-app`: wallets as payment methods of their own, in `references/payment-extensions.md`, "Wallets: Apple Pay and Google Pay". An Apple Pay extension such as `{ "id": "adyen_apple_pay", "type": "payment", "name": "Apple Pay" }` stands next to the app's card gateway, the provider's domain association file goes to `.well-known/apple-developer-merchantid-domain-association`, the component creates the session for `context.domain` (Adyen Web's `domainName`) and renders nothing where the browser can't pay with Apple Pay. Google Pay needs no file.
- `swell-app`: `context.domain` in every component, in `references/components.md`, "Props": the hostname of the page that shows the component, a checkout's custom domain included. The frame sets it on every render, and a host's `mount` and `update` leave it out (`ComponentInput.context` is `Omit<TContext, 'domain'>`). `checkout-components.md` and `payment-extensions.md` list it in the context, typed as `SwellCheckoutContext.domain` and `SwellPaymentContext.domain`. Typed from `@swell/apps-sdk` 2.2.7 and `@swell/app-types` 1.5.3.
- `swell-app`: in Checkout V2 every app payment method's component loads with the payment step, and a component that renders nothing hides its method in the list and in the step's summary until it renders again; the first shown method stands in for a hidden chosen one. `payment-extensions.md`, "Lifecycle and Rendering". The classic checkout lists every method.
- `swell-themes`: building a theme for a merchant's store, in `references/wave.md`, "Required apps" and "Preview and testing". Propose the apps first, from `swell app search --installed` and `swell app search <keywords>`, with what each adds, whether it's installed, its price and whether it uses AI; once the merchant agrees, install the free ones with `swell app install <slug>` (`--ai` only for an AI app the merchant agreed to) and leave paid apps to the merchant; build around them with fallbacks. `swell app push --storefront-id <id>` pushes the theme into the storefront the user named (a Wave storefront's "Build it with your coding agent" prompt), and never makes a second storefront. Needs `@swell/cli` 2.9.56.
- `swell-storefront-extensions`: fonts in `references/embeds.md`. A script block uses the theme's fonts; Wave's CSP allows no other font host, and a component block may load fonts from its app's origin.
- `swell-storefront-extensions`: the rest of the app blocks standard, in `references/embeds.md`. Page props (`type: "page"`, `from: app | store`, Swell CLI 2.9.51); a block's `sample` for editor previews (`{source | data, height?}`, CLI 2.9.52) with `storefront.mode: "editor"`, `page.sample` and `context.sample`; app words in `storefront.text` (CLI 2.9.52) with `context.text` and `t`; the full mount context (`locale`, `href`, account and app page details, `page.body`, `data`, `cart`, the drawer's `drawer: true`), checked before use; `context.cart` (`add`, `setPoNumber`, `open`, `count`); `hidden` for a block with nothing to show; inline block sizing; translated `text` and `textarea` settings; a component block's `context.page` and fallback; the Lighthouse rule; the component token. `references/data-and-pages.md`: an app page's `block`, and page-scope sources and app pages with params push since CLI 2.9.45, which `swell-themes` `capabilities.md` follows.
- `swell-storefront-extensions`: record pickers and suggested positions for embed blocks, in `references/embeds.md`. Props of type `product`, `products`, `category`, `categories`, and `record` or `records` with `collection` (one of the app's own models) let the merchant pick records; the lists take `max` (1–50, default 10), pickers take no default, and the block gets ids only and reads its own data. A block's `placements` (`section`, `inline`) and `position` (`{page, after?|before?, section?}`): a storefront never places a block by itself, the merchant adds it at its position with one click or the editor's `?add=<app>:<block>` link, push refuses a bad position and storefronts read it leniently. On product pages a position names `"main"` instead of a theme's section type; elsewhere a core section type (`account_view`, `cart_items`, `cart_summary`) or none; a block that repeats a theme feature, such as a rating, declares no position.
- `swell-app`: `props.cart`, in `references/checkout-components.md`, "Changing the cart". Every component on the checkout steps changes the cart with the swell-js cart methods (`addItem`, `updateItem`, `removeItem`, `setItems`, `applyCoupon`, `removeCoupon`, `applyGiftcard`, `removeGiftcard`): a placed one and a carrier's inside its delivery option, typed as `CheckoutComponentProps`, and a payment method's inside its method, typed as `PaymentComponentProps`; `shipping-extensions.md` and `payment-extensions.md` say so under "Checkout Component". Each runs in turn with the shopper's own changes after a payment in progress, resolves with the new cart once every component has it, and rejects with the server's message for the component to show, "Item not found" or "Gift card not found" for a line or gift card the cart no longer has. A payment method's own component that calls one while its payment runs is refused at once with "The cart can't change while the payment runs." A component on the steps mounts again without `props.cart` as the order is placed. The checkout reads the cart again once a component's `props.fetch` request to the app's own origin other than `GET` and `HEAD` settles, and as a step opens. Gift cards in `context.cart` carry their `id`. Needs `@swell/apps-sdk` 2.2.0 and `@swell/app-types` 1.5.1.
- `swell-app`: the checkout editor's preview, in `references/checkout-components.md`, "In the editor's preview". It is the checkout on the merchant's test cart with the editor's unsaved changes over it, and runs placed, payment and carrier components as on a shopper's checkout: with a component token, `setValue` writes, `props.cart` methods and payments on the test cart, and the delivery options the rate functions return. `shipping-extensions.md` and `payment-extensions.md` say how their components show in the preview, and `context.method.id` is the service `id` the rate function returned.
- `swell-app`: a shipping extension's component, in `references/shipping-extensions.md`, "Checkout Component". One per extension, bound with `extension: { id }` and the target `checkout.delivery.methods`, it shows in Checkout V2 inside the delivery option the extension rated, reads `context.method` and the cart, keeps the shopper's choice in the app's own cart fields and holds Continue with `setValidity`. The rate function reads those fields, and the platform rates the cart again in the write that changes them, from the checkout, the app's backend or swell-js. Enabling the carrier brings its component, with no placement, and the merchant fills its placement settings in the checkout editor. Push refuses a second component of a payment or shipping extension at the same place, and any checkout target outside its option; the editor offers its placement settings only. A change of the app's own fields rates and taxes carts, orders and subscriptions again, as an address change does, and they pass from an order to its subscriptions and from a subscription to its orders and invoices. Push refuses placement setting keys other than id, type, label, description and placeholder. A payment method's component shows there too, under "Inside the method", with its placement settings. `references/tax-extensions.md`, "Shopper Input": tax input such as a VAT ID comes from a placed checkout component, and a change of the tax app's own cart fields applies taxes again in the same write. `checkout-components.md` lists `checkout.delivery.methods` with `checkout.payment.methods` and adds `context.method`. Needs `@swell/apps-sdk` 2.2.0 and `@swell/app-types` 1.5.1.
- `swell-app`: `ui-kit.md` says `swell app push` sets `ui: true` for a component whose JSX, in the app's own files it imports, uses a `<swell-*>` element, and a component that creates one another way sets it itself. A function's `req.swellContext` has `accountId` on storefront calls too.
- `swell-app`: app secrets, in `references/settings.md`. `swell app secret set|list|unset` keeps the developer's own credentials, the same for every store, and deployed functions read them as `req.appSecrets`: not workflows or frontends, and empty in functions that run locally under `swell app dev`. A change reaches every installation within a minute, live included. Needs `@swell/cli` 2.9.43 and `@swell/app-types` 1.4.1.
- `swell-app`: OAuth connections, in the new `references/oauth.md`. One callback URL per app (`swell app info`), a start route that calls `req.oauth.start()` for a signed-in store user, a Connect button in an app component, and a GET callback function that reads `req.oauth.callback`, exchanges the code, saves the token in settings and answers `{ redirect }`. The callback always runs deployed.
- `swell-app`: channel apps, in the new `references/channel-apps.md`. A `channel` app lists a store's products on a marketplace or a product feed: `swell create app -t channel`, `sales_channels` in `swell.json`, how the merchant connects the app to a channel, reconciling the catalog on `sales_channel.mode_updated`, syncing one listing by `$in_channel`, and what turning off, uninstalling and reinstalling do. Needs `@swell/cli` 2.9.46 and `@swell/app-types` 1.5.0.
- `swell-backend-api`: sales channels, in `references/products-inventory.md`. `$sales_channel` reads the Online Store's catalog, a channel's, or both; `sales_channels.<slug>` on a product includes or excludes it; `GET /settings/sales_channels` lists the channels. A plain `GET /products` returns products hidden from storefronts, so a storefront rendered with a secret key reads with `$sales_channel: { online_store: true }`.
- `swell-backend-api`: "Attribution" in `references/orders-payments.md`. An order's `attribution` has the shopper's consent and visits; the device, click ids and ad cookies are ad signals read with `expand` and the `read_adsignals` permission, removed after 30 and 90 days. An ads app sends a purchase only with `consent.effective.marketing`. `swell-app` lists the scope in `references/permissions.md`.
- `swell-frontend-api`: consent for ad attribution, in the new `references/consent.md`: `swell.consent.set()` from a consent banner (swell-js 5.9.4; 5.11.0 on a storefront Swell doesn't serve), where Swell captures landings, and the `swell-visitor` cookie.
- `swell-frontend-api`: only products in the Online Store sales channel are returned. A cart add by id still takes a hidden product.
- Evals cover channel app routing and sync, server-rendered catalogs, per-installation OAuth credentials and purchase events with restricted consent.
- `swell-themes`: a new skill for storefront themes. Wave themes in `references/wave.md`: the layers, sections and blocks with their code and style rules, ui-kit, store data and the `site` prop, templates, section groups, design settings with font faces, theme settings, Store text, menus (including setting a storefront's menus with `PUT /:storefronts/<id>/configs/menus`), required apps, checks, preview, updates and SEO. `references/wave-migration.md` is the step-by-step for rebuilding an existing site in code, from capture and catalog import to comparing against the source; `references/capabilities.md` says how common storefront features are built (theme section, Swell, or an app) and lists the real limits of theme code. `references/proxima.md` covers Liquid themes and `swell theme pull`, `dev` and `push`; `references/theme-store.md` covers client themes, selling, listing and licensing. A rebuild starts by asking how close it should be: recreate it closely, take its look and feel, or start from a theme. Wave and Proxima are treated as storefront apps like any other, each with its own theme format and extensions, and Wave, not Proxima, is the recommendation for moving a Shopify theme.
- `swell-storefront-extensions`: a new skill for what an app adds to storefronts: embed blocks (choosing a script block, a component block or no block, `swell create block`, the block registry, the app proxy, `clientIp` and `X-App-Authorization`, CSP, errors), data sources (collection and function sources, scopes, placeholders, caching, `app_data`), actions (`AppAction`, the storefront's checks, effects), app pages and product ratings, with the public route functions behind them and who the shopper is. It notes that `swell app push` refuses `page`-scope data sources for now, so app pages with params can't be deployed yet.
- `swell-backend-api`: `references/products-inventory.md` says how to put a product in categories: `categories: [{ parent_id }]`, or `category_id` for the primary one. Writing `category_index` creates no link.
- `swell-app`: the Swell UI kit (`@swell/swell-ui`) for an app's UI, in the new `ui-kit.md`. A component with `ui: true` in its `config` gets the kit from the platform, configured like the host: hosted checkout passes its look to payment components, and admin field components draw the kit's default look. The build leaves imports of the kit out of the component bundle. A frontend installs the kit from npm and loads it in the browser only. Needs `@swell/cli` 2.9.36 and `@swell/apps-sdk` 2.1.0.
- `swell-themes`, `swell-storefront-extensions`: what `@swell/wave-theme-core` 1.1.0 ships (on stores running Wave 1.0.16 or later), replacing the "coming" notes. ui-kit `Carousel`, which works with no JavaScript (`perView`, `peek`, `loop`, `autoplay` in seconds and off by default, `ratio`, `label`, `labels` from `carouselLabels(t)`, restyled through `.uk-carousel*` and `--uk-carousel-*`), the core `slideshow` and `product_carousel` sections, a block's `section.index`, and the rule that nothing moves by itself but `Carousel`. The core `app_form` section and the `app_action` field (`AppActionData`), which Wave's AI uses for installed apps' forms, and how an app writes its fields for it (readable ids, hidden fields sent empty). The style limits: 8 KB per section type, 64 KB for a template's own section types and 32 KB for the section groups a page shows, reported by `swell theme check` as `page_styles` and `group_styles`.
- `swell-themes`: what `@swell/wave-theme-core` 1.2.0 ships (on stores running Wave 1.0.19 or later), in `wave.md`'s new "What Wave draws" and `capabilities.md`. Platform UI v1: `platform-ui.json`, the names a theme may restyle in what Wave draws, the frame tokens in `settings.json` (`--uk-drawer-width`, `-side`, `-phone`, the backdrop, the page-load bar, `--uk-side-width`) and the `platform_ui` warning. The optional overlay templates `cart-drawer`, `cookie-banner` (`ConsentBanner` with a `layout`, or the theme's own markup with the `data-site-consent-*` hooks), `search-suggest` and `cart-added`, with the core sections `cart_drawer_head`, `cookie_banner`, `search_suggest` and `cart_added`. The `"controls": "cart_after_add"` setting mark (drawer, cart page or notification). A theme's own markup for the Added state, notices (`NoticeTemplate`), the page-load bar (`PageLoadBar`), the skip link and sidebars (`GroupSlot`). The core header's `split` layout, `cart_link` and `load_bar`; `QuickAdd`'s `{price}`; the password page (`password_form`, `PasswordForm`); the new core section ids and Store text keys a theme made on 1.1 must not reuse; and the core types, Store text areas and check rules the reference was missing (`store_access`, `consent`, `reserved_id`, `localization_switcher`, `store_text_vars`).

### Fixed
- `swell-app`: `components.md` says any page, custom domains included, can embed component frames, as the frame page sends `frame-ancestors *`; a page with its own Content Security Policy allows the frames in `frame-src`.
- `swell-app`: hooks on an update get only the changed fields in `req.data`, and the docs now say so. `functions-hooks.md`, `shipping-extensions.md` and `tax-extensions.md` read the record from `{ ...req.data.$record, ...req.data }`, and the shipping and tax examples no longer read `req.data.items`, which is absent when a shopper changes only the address. `shipping-extensions.md` also notes that a change of items alone re-rates only when a shipping service is selected.

### Changed
- `swell-app`: a payment extension's `method`, else its `id`, is its method id: the store method `methods.<method id>`, its billing details `billing.<method id>` and `context.method.id` in its component (`payment-extensions.md`, "Manifest"). `method: "card"` makes the app the card gateway whatever its extension `id`, and checkout finds a method's component by the method's `extension_config_id`. Push refuses the id of one of Swell's own payment methods, with a message that names the fix, and the dashboard shows a method id another app uses as "Used by <App>". `app-integrations.md` no longer says `method` never renames the method or that a card gateway's extension needs `id: "card"`, and `swell inspect extensions` needs `@swell/cli` 2.9.57 to find a method under its method id.
- `swell-storefront-extensions`: Wave renders an embed block as `<div class="swell-app-block" data-app-block="<app>/<block>">` (`uk-app-embed` / `data-app-embed` before December 2026). `swell-themes`: a theme has no section type named `main`, the name app blocks' positions use for the page's main section.
- `swell-themes`: page alternates are layouts, not pages. A content page, product or category chooses one with its `theme_template`, the same on every storefront, and a storefront whose theme lacks it uses the base template. Content pages are store records, so a theme ships layouts only. A `page` layout's `content_page` field stays `current`. Wave shows a `page.<name>` layout's title without a trailing " page" or " layout". The migration guide sets each page's `theme_template` when it adds an alternate.
- `swell-app`: shipping and tax extensions each have their own reference, `references/shipping-extensions.md` and `references/tax-extensions.md`, in place of `references/shipping-tax-extensions.md`.
- `swell-frontend-api`: in `references/consent.md`, any explicit answer, a decline too, starts the shopper's record and sets `swell-visitor`, also on an untagged page. After a full decline the record keeps only the answer, and orders carry the visitor id with the consent but no device.
- `swell-backend-api`: `channel` on carts, orders and subscriptions has a new shape. `channel.type` is `online_store` or `channel_app`, what created the record moved to `channel.source`, and `channel.slug` names the sales channel of a channel app's sale. A filter on `'channel.type': 'app'` no longer matches: `references/orders-payments.md`, "Channel".
- `swell-app`: two different apps can't be installed with the same ID in one store environment. Push and install stop with `[APP_ID_IN_USE]` before any prompt, and their old prompts that replaced the other app are gone. `swell app uninstall` (until now `swell app _uninstall`) takes the app's record id, and `--clear-settings` and `--clear-data` delete what an uninstall otherwise keeps. `--replace-app` on push and install replaces an installed app with the developer's own and moves its settings and data. `references/app-publishing.md`; needs `@swell/cli` 2.9.45.
- `swell-app`: the skill no longer says functions have no secrets, or that a secret the merchant must not see has to live outside the app.
- `swell-backend-api` and `swell-app`: install `@swell/apps-sdk` without `@next`. 2.x is the `latest` release.
- `swell-app`: full access is written `all` in `permissions`, as `swell create app` now scaffolds it. An empty or absent array still means full access, but that meaning is deprecated. Replacing `[]` with `all` keeps an installed app's keys.
- `swell-app`: a `theme` app, `swell theme` commands and theme editing route to `swell-themes`, and blocks, data, forms and pages an app adds to storefronts route to `swell-storefront-extensions`. The skill no longer says themes are covered by no skill.
- `swell-app`: an app's price is set in the partner dashboard (Edit price), not in `swell.json`. The `swell.json` price fields are ignored, and push warns about them. `app-publishing.md` "Price" gives the limits and what existing installs pay when a price changes.
- `swell-app`: every app payment method is charged in two phases, as the built-in methods are: `payment.charge` authorizes with `captured: false` when the order is placed and captures the same payment with `captured: true` and its `transaction_id`. A handler that cannot authorize separately answers the authorize call with `captured: true`. `payment.void_charge` releases an authorization that is voided.

## [0.12.0] - 2026-11-02

App platform fixes, third group: storefront access to app data, routes, hooks, push and inspect, dashboard actions and settings, components and webhook signatures behave as the skills now state, and the workarounds for the fixed bugs are gone.

Baseline: `@swell/cli` 2.9.33, `@swell/apps-sdk` 2.0.0-alpha.9 (`next`), `@swell/app-types` 1.3.1. A workflow's refused write throws once the workflow is pushed with this CLI, and `verifySwellWebhook` in this SDK requires `url`.

### Added
- `swell-app`: `swell inspect components` lists the built components with their targets and extension, and `swell inspect frontend` shows the hosting, the framework and the app address.
- `swell-app`: `swell create function <name> action -y` scaffolds an action function.
- `swell-app`: components get the dashboard's `theme`, `'light'` or `'dark'`, and the frame's root carries it as `data-theme` and `color-scheme`.
- `swell-app`: an action field can open a `link`, as a view action does, and action `conditions` read the app's settings as `$settings`.
- `swell-app`: settings sections with a `position` come first, and a section's `description` and a field's `hint` show with Markdown links.
- `swell-app`, `swell-frontend-api`: a path below an app record, `/apps/<app_id>/<collection>/<id>/<field>`, reads and writes by the record's rules.

### Changed
- `swell-app`, `swell-frontend-api`: an expanded link, a link's fields listed in `public_permissions.fields` and a model's `expands` bring what a storefront read of the linked model returns. The `params` of an `include` or of a model's `expands` name fields the record's read returns, and cannot set what the second read is limited by.
- `swell-app`, `swell-frontend-api`: a route gets the query along with any body, and a body that is not JSON as text. A call through the gateway without a key reaches the live environment. A route never gets the caller's `Swell-*` headers or, from another origin, the shopper's session cookies.
- `swell-app`: Swell withholds a shopper's session from another origin's writes, as it does a store user's.
- `swell-app`: hooks get each app's data by its slug as the write's operators leave it, on a create too, and the app operators a hook returns apply in its turn.
- `swell-app`: a scheduled run whose time has come when a write sets it continues that write's chain.
- `swell-app`, `swell-backend-api`: a workflow's write refused by validation throws, as in a function, and fails the step without retries.
- `swell-app`: `swell app push` never uploads `.env` or `.env.*` files and `swell app pull` never writes them. Push names each file Swell refuses with its reasons, warns about `_` in config file names and about extension fields nothing reads, refuses a new component whose name would never load, and switches the app's auto-disabled functions back on. `swell inspect functions` marks failing and auto-disabled functions and those of an inactive app.
- `swell-app`: link actions are added to a view's defaults, as function actions are. Push refuses `record_actions` and an `admin_zone` the collection's pages do not have. A `field_group` is a tab at the top level and shows in place in a row.
- `swell-app`: the dashboard passes the query to the frame and signs the store user in on `"target": "blank"` links. A link to another address opens only over http or https.
- `swell-app`: every handler of a component event runs, in the order registered, and a provider modal covers the page from any component.
- `swell-app`, `swell-backend-api`: `verifySwellWebhook` needs `url` and refuses a request Swell signed for another endpoint. The signature's `aud` is the webhook's address.
- `swell-app`: `swell inspect extensions` checks the method and the gateway record and reports `app id mismatch`, `id mismatch` and `settings unavailable`. An extension's settings panel takes `_` and `-` in its id as the same, and does not fall back to the id when `setting` names no config.
- `swell-app`: `DESCRIPTION.md` takes Markdown without HTML, and a route that admits only admin component calls answers 403 to `swell api`.

### Removed
- Workarounds and warnings for the fixed bugs: routes that drop the query or a body that is not JSON and need a key for a public call, an `Origin` check in shopper writes, `result.errors` checks after workflow writes, `--force` pushes to switch functions back on, `.gitignore` as what keeps `.env` files out of a push, kebab-case names to keep the dashboard's settings and gateway lookups working, inert extension fields, the route scaffold for action functions, link actions that drop Save and Delete, a frame address without its query, a visible render before a provider modal, a component handler that only runs when registered first, and silent `record_actions` and `admin_zone`.

## [0.11.0] - 2026-10-29

Sales channel: carts, orders and subscriptions record what created them.

### Added
- `swell-backend-api`: "Channel" in `references/orders-payments.md`. `channel.type` and the id each type carries, inheritance from cart to order and from order to subscription, only the ids that apply, no `channel` (or `null`) on records created before the release, a storefront's name through `GET /:storefronts/<id>`, and filtering on `channel`. `channel` and `attribution` are set by the platform: a value in a body is dropped without an error, and a later release refuses it with `READONLY`.
- `swell-backend-api`: `references/writes.md` says an import keeps the source platform in a field of its own, because `channel` in an import body is dropped.

## [0.10.0] - 2026-10-27

App platform fixes: app fields and app features behave as native ones, so the skills state the contract and drop the workarounds for the fixed bugs.

Baseline: `@swell/cli` 2.9.32, `@swell/apps-sdk` 2.0.0-alpha.8 (`next`), `@swell/app-types` 1.3.0. `req.environmentId`, `req.app.frontend_url`, workflows' `req.appValues` and a thrown `SwellError`'s `retryAfter` come from the code push bundles, so a function gets them on its next push with this CLI.

### Added
- `swell-app`: `swell app action <id>` runs an app action as a dashboard user does, with `--record`, `--ids` or `--all`, `--values` and `--live` (`references/actions.md`, "Verify").
- `swell-app`: `req.app.admin_url` and `req.app.frontend_url` in functions and workflows, `{{ app.admin_url }}` in notification templates, and `req.environmentId` in functions.
- `swell-app`, `swell-backend-api`: webhook requests are signed. `verifySwellWebhook` from `@swell/apps-sdk` checks one against the body as received and returns its event and store; `references/events-webhooks.md` says how to verify without the SDK. The `Swell-Store-Id` header names the store.
- `swell-app`, `swell-backend-api`: `retryAfter` on a thrown `SwellError`, and a `Retry-After` header on a webhook's failure answer, put off the next attempt.
- `swell-backend-api`: a `PUT` with `where` updates the record only while it matches, so it can claim a record for work that must run once; a `unique` field holds under concurrent writes.

### Changed
- `swell-app`: a hook can name any declared event, the domain events of standard models and custom events included, and runs inside the write that triggers it. Hooks of one app on the same event run one after another in name order.
- `swell-app`: a scheduled function keeps one pending run per record: a new time moves it, an empty time or conditions that no longer match cancel it.
- `swell-app`: a function's or hook's own writes do not wake it, an update that changes only app fields wakes only the apps whose fields it changed, writes by functions run functions for at most 10 events of a record per request, and hooks nest at most 10 levels. Runs of a function for one record go one at a time.
- `swell-app`, `swell-backend-api`: each event's delivery retries on its own count of failures.
- `swell-app`: a function's log says when its run timed out.
- `swell-app`, `swell-frontend-api`: what each public permission of an app model does. `scope: 'account'` and `input.scope: 'account'` need a login for every call, a create included; a storefront write answers with the record's `id` and public fields; an app's public fields on standard models reach any storefront key.
- `swell-app`: app webhooks start enabled (`swell create webhook` writes `enabled: true`, `--no-enabled` for one that starts off), and a webhook's event types are checked on write.
- `swell-app`: notifications bind to `created`, `updated` or any event the collection declares, including one an app adds to a standard collection, and every kind of condition reads `$settings`.
- `swell-app`: Swell refuses an action whose `record_id` is not a record of its collection, and only a run that an action starts has `$action`.
- `swell-app`: `swell app push` exits non-zero when a file fails, and fails a file whose action names no action function of the app.
- `swell-app`: a one-call payment extension gets `captured: true`, the tax phases run together, and an extension's `enabled` means what it means on the native settings record.
- `swell-app`: the App Store listing is filled from `swell.json`, `DESCRIPTION.md` and image files on every push that changes them; an extension's icon fields show its images; release checks that the listing is complete.
- `swell-app`: workflows have `req.appValues`, and `req.swell` calls name their result type.
- `swell-backend-api`: an app is named by its `swell.json` id in `/:models` and webhook event entries. App fields take field operators and paths as the record's own fields do, and queries address them by path, `group` included.
- Evals that graded the old behaviour grade the new one.

### Removed
- Workarounds and warnings for the fixed bugs: hooks folding into `updated`, one hook per app and event, the 75,000-byte response limit, sentinel fields against hook loops, URL secrets and IP allowlists in place of webhook signatures, `captured` read as `undefined`, hand-built action requests, the `$app` envelope built by hand in workflows, and listing images that a rename unbinds.
- `swell-app`: the claim that `swell app push --force` overwrites the app's name, description and icon.

## [0.9.0] - 2026-10-15

Payment components: checkout payment UI on the app components iframe contract.

Baseline: `@swell/cli` 2.9.28, `@swell/apps-sdk` 2.0.0-alpha.7 (`next`), `@swell/app-types` 1.2.9.

### Changed
- `swell-app`: the checkout component section of `references/payment-extensions.md` is rewritten for the new contract. A component declares `extension: { id }` and `targets: [{ id: 'checkout.payment.methods' }]`, receives `context: { cart, method }`, registers `on('submit')` and `on('redirect')` handlers that return `{ billing }`, and reaches the extension's `payment.create_intent` and `payment.get_intent` hooks with `call('createIntent' | 'getIntent', data)`. It includes push errors, the billing persistence contract, rendering in hosted checkout and merchant storefronts, and updated verification steps.
- `swell-app`: `references/components.md` points payment components at the same iframe mechanism, documents `call`, mounting a place with `mount(el, { target, select })` (the platform returns every component of the store's active apps that declares the target, the host's `select` picks which to mount) and the `vaultUrl` option; `app-integrations.md`, `shipping-tax-extensions.md` and `SKILL.md` follow: hosted checkout selects the component of the method's app and extension.
- `swell-app`: `swell create component <Name> --extension <id> --target <id>` adds the fields to the generic component template; the CLI checks the extension and the shape of `targets`, the platform validates target ids and each target's requirements on push (`checkout.payment.methods` needs a `payment` extension).
- `swell-app`: the component gets the whole cart as `context.cart`.
- `swell-app`: `references/payment-extensions.md` describes server-side finalization for a card gateway that saves cards: the capture is the claim, a saved card is the fallback, fail closed on a captured payment with no owner, subscriptions through the card token, and slow charges finished asynchronously (`async: true`, a workflow, a sweep).

## [0.8.0] - 2026-10-12

App components: an app's own Preact UI rendering admin content fields.

Baseline: `@swell/cli` 2.9.27, `@swell/apps-sdk` 2.0.0-alpha.6 (`next`), `@swell/app-types` 1.2.9.

### Added
- `swell-app`: `references/components.md` documents app components in admin content fields (`type: "component"`): files and names, build limits, props, stored types and push checks, layout, focus and modals, calling functions and `/app-api` with `props.fetch`, development, and rendering on other pages; cross-references added to `SKILL.md` and to the content-model, route, frontend, dashboard-frontend, CLI and extension references.

### Changed
- `swell-app`: from CLI 2.9.27 push hashes the files a function or component imports, so a lib-only edit no longer needs `--force`.

## [0.7.0] - 2026-10-08

The set is restructured around what is being built. `swell-app` owns the app — scaffolding, resources, runtime clients, frontends, deployment — and two API skills own what the Backend and Frontend APIs do, inside an app or outside one. Each skill was verified by fresh agents building from it alone on a test store: four apps, eight standalone backend integrations, four independent storefronts and three apps that use all three skills.

Baseline: `@swell/cli` 2.9.25, `swell-js` 5.9.2, `swell-node` 6.0.5, `@swell/apps-sdk` 2.0.0-alpha.4 (`next`).

### Changed
- **`swell-backend` is replaced by `swell-backend-api` and `swell-storefront` by `swell-frontend-api`.** The old skills are removed. Claude Code: `claude plugin marketplace update swell`, then `claude plugin update swell@swell`. `npx skills`: `npx skills add swellstores/skills` and `npx skills remove swell-backend swell-storefront`, each with `-g` for a global install; `npx skills update` alone does not install the new skills. The README's "Upgrade" section has the details, including the move from the `swell-app@swell` plugin of 0.3.0 and earlier.
- The API skills apply inside Swell apps as well as to independent integrations and storefronts, and compose with `swell-app`: the app skill supplies the runtime clients, the API skills explain their operations.
- `swell-app` now covers code-based storefront apps, with managed frontends as the default (Vinext for storefront and dashboard apps, React for dashboard apps without SSR). Proxima / Liquid themes stay out of scope.
- `swell-app/SKILL.md` is rewritten around the building blocks an app is made of; authoring and debugging detail moved into references (`data-models.md`, `functions.md`, `permissions.md`, `settings.md`, `webhooks.md`). `actions.md` is rewritten from runs on a test store.
- API examples are client-neutral: a single write is given as method, path and body.
- Each rule is stated once, in the reference that owns it. Both API skills stay near their previous size.

### Added
- `swell-app`: `frontend-dashboard.md` (embedding, navigation, store-user authorization, preview), `frontend-storefront.md` (storefront association, addresses, shared sessions), a redesigned `frontend.md` (templates, runtime boundaries, frontend endpoints against app functions, self-hosting on Cloudflare and switching from managed hosting).
- `swell-app`: third-party callbacks through a route function addressed with the app's public key, what reaches `req.rawBody` from an outside caller, cron syntax and time zone, and one permissions policy for scoped apps.
- `swell-backend-api`: `orders-payments.md` (orders, shipments, payments, refunds, returns, invoices, subscriptions), `products-inventory.md` and `accounts.md`, split out of `commerce.md`; standalone client rules for `swell-node`, the Apps SDK Backend client and direct HTTP on the entry page; how an app's collections and fields are addressed from outside the app.
- `swell-frontend-api`: `clients-sessions.md` (replaces `ssr.md`: clients, cookie adapters, sessions, caching), `cart-checkout.md` (replaces `checkout.md`, with one statement of how failures arrive) and `accounts-subscriptions.md`.

### Fixed
- Backend API: the object form of `aggregate` takes named stages; a `PUT` to a missing id creates the record; a `/:transaction` drops `$app` values without an error; events recorded while a webhook is switched off are never delivered; `paid` stays true after a refund; a subscription cancel needs `cancel_at_end` in the body in both directions; a `PUT` that changes a stock adjustment's `quantity` is refused; a cart keeps the discounts it was given until `$promotions: true` or a rewritten code.
- Frontend API: `swell.create()` clients are isolated from swell-js 5.9.0, so the shared-state warnings are gone; a product's `price` is already the sale or customer-group price; cart item calls can reject as well as resolve with `errors`; a second `cart.submitOrder()` returns the order; card elements exist for Stripe, Quickpay and ConvesioPay only; `{ cancel_at_end: false }` alone cancels a scheduled subscription at once; a missing record reads `null` or an empty string; GraphQL takes the public key bare in `Authorization`; the TypeScript notes match the 5.9.2 declarations.
- `swell-app`: model event names use the short form only (the model-qualified form is refused at push); the note on JSON-manifest validation in CLIs before 2.9.24 is removed; `config.extension` is required on functions serving an extension slot.

### Removed
- `swell-backend` and `swell-storefront`.
- Undocumented request flags and internals, except where developers.swell.is documents them or a common task needs them.
- Workarounds for defects fixed in current `swell-js`, `swell-node` and CLI releases.

## [0.6.0] - 2026-10-06

Covers platform and CLI changes through 2026-10-06, plus the fixes merged since 0.5.0.

### Added
- `swell-app`: `references/actions.md`, covering app actions (dashboard buttons that run app functions or workflows): where they render (the settings Actions menu, view `actions`/`extra_actions`, list `bulk_actions`, `type: "action"` fields), the `action: true` trigger, the `$action` context and the bulk `selection.query`, dialogs, how view defaults merge or get replaced, permissions (admin users only, refused through `$call` and the storefront gateway, role checks), local-dev behavior and testing, push and run-time error codes, the minimum `@swell/cli` (2.9.23) and `@swell/app-types` (1.2.6) versions, and an id-cursor recipe for bulk actions whose writes change what the list filters on.

### Changed
- `swell-app`: workflows are available on every store. The beta feature gate and its `workflow_beta_*` errors are gone. Workflows can declare `action: true` to be started by app actions, can read and update their own app's settings at `/settings/<req.appId>`, and their runs are listed in a Workflows tab on the app's dashboard page.
- `swell-app`: content-model actions are no longer links only. Function actions, bulk actions, and action fields write data from the dashboard, on app collections and on standard pages. A view's `actions` made entirely of function actions are added after the defaults instead of replacing them.
- `swell-app`: `swell app dev` also runs action functions locally; workflows started by actions run the pushed version.
- `swell-app`: JSON-manifest validation works again from `@swell/cli` 2.9.24, which validates against draft 2020-12; the workaround now applies only to older CLIs. Tests scaffolded by 2.9.24 also define a `SwellResponse` global.
- `swell-app`: the new `secret` settings field type masks the input in App Preferences but stores plain text, so settings are still not a secret store.
- `swell-app`: an app's functions can call each other with `PUT /:functions/app.<app slug or id>.<name>` and a `$call`-only body, with no `permissions` entry needed.
- `swell-app`: always declare `permissions` (#5); `req.isLocalDev` no longer needs a cast, and the tests-scaffold vitest pin note is removed (#6); the frontend reference is corrected for admin and integration app frontends (#9).

## [0.5.0] - 2026-08-29

Source-verification pass: 1,128 factual claims across all three skills were checked against platform, CLI, and SDK source, then the result was adversarially reviewed and re-verified. 437 corrections and additions applied across two rounds; where developers.swell.is and the platform's source disagreed, the source won.

### Fixed
- Write semantics: array elements **without** an `id` merge **positionally by index** on a plain write (only id-bearing elements align by id) — a short array silently rewrites the wrong records.
- Transactions are not atomic against validation failures: only request errors (not-found, permission, conflict, timeout) roll back; a child op's field-validation failure leaves the other operations committed.
- Storefront gateway: on **GET** the gateway re-materializes data as real URL query parameters, so `req.query` **is** populated; the drop-the-query behavior applies to non-GET methods only.
- `swell api` defaults to the **test** environment (`--live` for live data) — previously presented as equivalent to a live-key script.
- `page=all` is capped at the 1000-record query maximum and returns HTTP 400 beyond it.
- App release requirements have no two-tier split: every non-theme app needs `full_description`, `support_email`, a cover image, and an icon at release.
- `req.session` is `null` (not an admin session) when a route is invoked through `swell api`; only the storefront gateway attaches a session.
- Function responses are **truncated** at 75,000 bytes, not dropped — the caller receives an unparseable prefix.
- Settings group keys are kebab-cased from the filename (`settings/new_section.json` → `settings['new-section']`).
- Content views: a list view with no `nav` object gets no sidebar entry at all; a non-empty `actions` array replaces the view's defaults rather than appending.
- Corrected `swell.payment.tokenize()` (resolves `undefined`; results arrive via callbacks), `swell.card.createToken()` (rejects, never resolves with `errors`), iDEAL's absence from `handleRedirect`, validation-error shape (details are flattened, there is no `params` wrapper), `window` default (10), notification dispatch (create/update only), and event/webhook payload shape.
- Storefront exposure is opt-in: app extension fields on standard models are **not** readable through the Frontend API by default (the storefront field allowlist carries no `$app` entry), and app collections are invisible without `public_permissions` — previously both read as automatic.
- Checkout-proxied cart routes **reject**; only cart item routes resolve with an `errors` object. The storefront skill taught one uniform convention, which produced handlers that miss real failures.
- Generated product variants are created `active: true` (the `active: false` default applies only to hand-created variants), and `stock_tracking` must be set explicitly or stock never decrements — both silent failures in a bulk import.
- Hooks, async functions, webhooks, and notifications all stay silent for writes inside a `/:transaction`; `$filters.category` values OR rather than AND; `swell app dev` intercepts model hooks and events but not routes or cron; `nav.parent` sections without sub-items drop a collection from the sidebar entirely.

### Added
- `swell-backend`: `files-media.md` (the `/:files` collection and the base64 wire format that silently stores corrupt data), `promotions-discounts.md` (coupons and bulk code generation, gift cards, promotions, purchase links); commerce coverage for returns, invoices, product variants and options, and account authentication including the one-time `password_token` handoff; bulk-write control directives.
- `swell-storefront`: `ssr.md` (per-request clients, cookie bridging, and the state that leaks across visitors) and `catalog.md` (variant resolution, stock status, facet building); GraphQL (`/graphql/v2`, `/playground`), the shipped TypeScript declarations and where they diverge from runtime, and the third silent failure surface.
- `swell-app`: app permissions, the absence of function environment variables or secrets, `swell app pull` / `.swellrc` round-tripping, `swell app dev` environment takeover, notification dispatch controls, and push's silent per-file skips.

### Changed
- Trigger descriptions rewritten for clean routing: `swell api` moved to `swell-backend`, an explicit `theme`/`storefront` app-type exclusion added to `swell-app`, feature-level triggers added to `swell-storefront`, and cross-platform guards added to both new skills.

## [0.4.0] - 2026-08-29

### Added
- `swell-backend` skill — server-side Backend API integration: authentication and environments, live model discovery (`/:models`), querying (operators, search, expand/include, aggregation, localization/multi-currency reads), write semantics (deep-merge with merge-by-id arrays, update operators, linked collections, batch, transactions), events and webhooks (singular event roots, thin update payloads, retry/auto-disable behavior verified against the platform), and commerce lifecycles (derived statuses, payments/refunds, subscription billing anchors and proration, append-only stock ledger, account credit).
- `swell-storefront` skill — headless storefronts on the Frontend API with swell-js: client setup and session model (per-request `swell.create()` on servers), the two error modes, catalog/settings/content/localization, cart semantics, the full checkout flow (guest vs. logged-in, shipping rates, account credit behavior, hosted `checkout_url` fallback), payment elements/tokenization/redirect flows and saved cards, subscriptions, and calling app functions.

### Changed
- Repackaged as a single `swell` plugin bundling all skills (install with `/plugin install swell@swell`; the standalone `swell-app` plugin entry is retired — README documents the migration).
- `swell-app`: narrowed the trigger description so the three skills route cleanly (it no longer claims every mention of "Swell"); corrected webhook delivery numbers to platform behavior (10s timeout, ~4-day auto-disable window).
- README repositioned around full-platform coverage.

## [0.3.0] - 2026-08-28

### Added
- `swell-app` (v0.3.0): `app-publishing.md` reference covering the version → install → release lifecycle (`swell app version|install|release`), `swell.json` billing fields (`price`, `price_interval`, `price_trial_days`, `price_external`), and marketing fields validated server-side at release.
- Functions guidance: `req.reject()` / `SwellRejection` for blocking writes from `before:` hooks on any model, including standard models.
- Route guidance: hosted-gateway invocation (public key required in `Authorization`, environment selection by key, query-parameter forwarding rules through the gateway).
- Field-tested traps: stale function bundles after `functions/` subdirectory-only edits (`push --force`), `$app` array merge-by-id semantics (`$set` to replace), `swell create tests` dependency pins and missing `SwellResponse` global, settings select `options` shape, new-store test-environment gate on push.

### Changed
- `functions-hooks.md`: rejection semantics rewritten for the current platform — thrown errors (including `SwellError`) now uniformly fail open into `$function_errors` on all models; `req.reject()` is the only abort path; removed the obsolete `hook_reject_error` event property and app-own throw-to-abort guidance.
- Gate 3 / CLI Validation: documented the current CLI's JSON Schema draft mismatch (JSON-manifest validation fails with `no schema with key or ref …/2020-12/schema`) with a dts-plus-push fallback path.

## [0.2.0] - 2026-06-11

### Added
- `swell-app` (v0.2.0): `functions-workflows.md` reference for the Beta workflow kind (feature-gated; engaged only on explicit request or confirmed store enablement).
- Functions guidance: `req.swell.transaction()`, `$event.delivery` retry state, `SwellError` `retry: false`, `$app` deep-merge/`$set` write semantics, structured hook error bodies, normalized `$app` shape in hook data.
- Model/content guidance: app-field queries and link expansion on standard models, child app collection behavior, conditional `readonly`, record-action `conditions`, mixed app/native keys in view queries.

## [0.1.0] - 2026-05-07

### Added
- Initial release of the `swell` skills marketplace.
- `swell-app` plugin (v0.1.0) with the `swell-app` skill for Swell Apps development.
