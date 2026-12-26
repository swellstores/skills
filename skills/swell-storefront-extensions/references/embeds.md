# Embed blocks — `storefront.embeds`

An embed block is a widget a merchant places on a page, like a section: a booking calendar, a packages list, a gift card form. The app declares its blocks and the script that renders them; the storefront loads the script only on pages that place one of the app's blocks. Nothing is set up per store: every store that installs the app gets its blocks on every storefront that supports them.

## Choose: a script block, a component block, or no block

| The feature | Build |
| --- | --- |
| Interactive UI that shows store or app data and lets shoppers act (book, add to cart, subscribe, check a balance) | `script` block (the default) |
| The same widget several times on a page, or page-wide UI: a chat launcher, a sticky bar, an overlay | `script` block |
| Card details, passwords or other sensitive input; a third-party SDK that must not share the page; state the page must never see | `component` block |
| A value on every product card (a rating, a badge), or content search engines must index | **No block**: a data source the theme renders, or `product_rating` (`data-and-pages.md`) |
| A form whose logic stays on the server | **No block**: an action (`actions.md`) |

- **`script`**: one script per app, loaded once in the page, renders into each block's element. It matches the theme through CSS custom properties, each extra instance costs a function call, and it can open overlays. The merchant trusts it with the whole page, so it stays inside its own elements.
- **`component`**: an App Component in a frame on the app installation's own origin. The page can't see into it and it can't see the page. Each instance is a separate document plus a config request, so use one or two per page. It can't use the page's fonts, and its cookies and storage are third-party (Safari partitions them).

When unsure, choose `script`.

```sh
swell create block packages -y                                      # script block: frontend/public/embed.js, "integrity": "auto"
swell create block gift_card_form --render component -l "Gift card form" -y   # component block: components/GiftCardForm.tsx
```

Both add the block to `storefront.embeds` in `swell.json` (Swell CLI 2.9.41 or later). Then add its props and `swell app push`. A script block needs the app's frontend (the `swell-app` skill's `references/frontend.md`) to serve the script.

```json
{
  "storefront": {
    "embeds": {
      "version": 1,
      "script": "frontend://embed.js",
      "integrity": "auto",
      "connect": ["https://api.example.com"],
      "blocks": [
        {
          "id": "packages",
          "label": "Packages",
          "description": "Your treatment packages, as cards or a compact strip.",
          "icon": "package",
          "pages": ["home", "product", "content"],
          "props": [
            { "id": "layout", "type": "select", "label": "Layout", "default": "grid",
              "options": [{ "value": "grid", "label": "Cards" }, { "value": "compact", "label": "Compact strip" }] },
            { "id": "limit", "type": "number", "label": "Packages shown", "min": 1, "max": 24 }
          ]
        }
      ]
    }
  }
}
```

| Key | Description |
| --- | --- |
| `version` | `1`, optional |
| `script` | Required when any block runs in the page: a `frontend://<path>` link (≤ 500 characters) to a file the app's frontend serves, loaded from the installation's frontend origin |
| `integrity` | `"auto"`, or a `sha256-`/`sha384-`/`sha512-` hash. With `"auto"`, push hashes the file in `frontend/public/`, sets a sha384 `integrity` and a `v` query parameter, and switches to the new script once the frontend that serves it is deployed; your `swell.json` keeps `"auto"`. An explicit hash that doesn't match the file fails the push. |
| `connect`, `img` | Up to 10 https origins each that the script calls or loads images from (`img` also takes `data:`). The app proxy is on the page's own origin and needs no entry. |
| `blocks` | 1 to 20 |

No other keys. **The declaration is read whole**: one bad block or prop leaves out all of the app's blocks, and push refuses it, naming each problem.

**Blocks**: `id` (1–40 of `a-z`, `0-9`, `_`), `label` (1–80), `description` (1–300), `icon` (1–40 of `a-z`, `0-9`, `-`), `render` (`script`, the default, or `component`), `component` (component blocks only: a top-level file in `components/`), `pages`, `placements`, `position`, `props` and `sample`.

- **Page types**: `home`, `product`, `category`, `category_list`, `search`, `cart`, `content` (content pages and policies), `blog`, `blog_post`, `account` (account and sign-in), `not_found`. Default: all but `account`. A block in the cart drawer counts as `cart`. On a page type the block doesn't list, the storefront refuses to place it and shows only its fallback.
- **Placements**: `"section"` (a section of its own) and `"inline"` (inside a section that accepts app blocks, such as the product section's info column), each once. Default: `["section"]`. An inline block sizes to its content: it takes the width it's given, sets no fixed height and adds no outer margin.
- **Position**: where the block usually goes, so the merchant can add it there with one click (see "Suggesting a position" below).
- **Props**: at most 20, each `{id, type, label, description?, default?, options?, min?, max?, collection?, from?}`, type `text`, `textarea`, `url`, `number`, `boolean`, `select` (1–50 `{value, label}` options), `page` (below) or a record picker (below). A prop the merchant leaves unset is absent, so the block applies its own default. Saved values are a flat JSON object of at most 4,096 bytes: strings, numbers, booleans, and arrays of ids for the list pickers. Merchants can translate `text` and `textarea` values in the editor; the storefront resolves them for the page's language before the block gets its props, and the 4,096 bytes apply to each language's values.
- **Sample** (Swell CLI 2.9.52+): what the editor previews the block with, `{source | data, height?}`: exactly one of `source` (one of the app's `storefront.data` ids; the editor uses its declared `sample`) or `data` (JSON ≤ 8 KB), and `height` (40–1200) for the placeholder where the editor doesn't run the block. A bad `sample` is left out and the block kept. See "Previews in the editor".

### Page props

A `page` prop (Swell CLI 2.9.51+) lets the merchant point one of the block's links at a page of the storefront, such as where a View all link goes:

```json
{ "id": "invoices_page", "type": "page", "label": "Open invoices page", "description": "Leave empty for the app's own page.", "from": "app" }
```

- `from`: `"app"`, one of the app's own pages (`storefront.pages`), or `"store"` (the default): content pages, the fixed pages (`/`, `/products`, `/categories`, `/search`, `/cart`, `/account`, `/blogs`, the policies) and every installed app's pages. A single product, category, blog or post page can't be picked.
- No `default`: unset, the prop is absent and the block links to its own page.
- The value is a root path of at most 200 characters, with no query or fragment. An app page with params is saved with them filled in.
- The block gets the path without the language prefix: link to it with `context.href(path)`. A component block gets no `href` yet.
- The storefront checks the value on every save. If the page is removed later, the path stays and the editor warns on publish.

### Record pickers

A record picker lets the merchant pick store records for the block: "pick a product", "pick these packages".

| Type | Picks | The block gets |
| --- | --- | --- |
| `product` | one product | its id |
| `products` | a list of products | their ids, in the merchant's order |
| `category` | one category | its id |
| `categories` | a list of categories | their ids, in order |
| `record` | one record of one of the app's own collections | its id |
| `records` | a list of records of one of the app's own collections | their ids, in order |

```json
{ "id": "featured", "type": "records", "label": "Packages shown", "collection": "packages", "max": 6 }
```

- `record` and `records` need `collection`: one of the app's own collections as `models/` names it (`packages` means `apps/<app>/packages`). Never a standard collection's name (`products`, `categories`, `accounts`, `orders`…) or another app's: pick products and categories with their own types. The editor shows the picker disabled when the app defines no such model.
- The list types take an optional `max`, 1 to 50 (default 10): the most records the merchant may pick.
- Pickers take no `default`.
- **The block gets ids only.** The storefront never expands a picked record or puts its data in the page: the block reads its own data through the app proxy (or `fetch` in a component block), so a record's fields reach shoppers only as the app decides. A record deleted since it was picked is dropped; a single picker whose record is gone is unset.

## Placing a block

Merchants place blocks from the storefront editor, which lists every installed app's blocks with one field per prop; Wave lists them under **Add section › Apps**, and its agent can place them. A theme section can place one with ui-kit's `AppEmbed`:

```typescript
<AppEmbed app="my_app" block="packages" props={{ layout: 'grid' }} minHeight={240}>
  <p>{t('packages.fallback')}</p>
</AppEmbed>
```

The children are the fallback shoppers see before the block mounts, without JavaScript, and when the app isn't installed. Either way the storefront renders one element, `<div class="swell-app-block" data-app-block="<app>/<block>" data-app-props="<json>">…fallback…</div>` (Wave rendered `<div class="uk-app-embed" data-app-embed=…>` before December 2026); only the renderer writes `data-app-*` attributes. The editor canvas never runs app scripts or frames, only a labelled placeholder. A placed block whose app is uninstalled keeps showing its fallback until the merchant deletes it.

**Nothing to show.** A block with nothing for the current shopper (a guest, a customer with no records) sets `hidden` on its element and clears it when it has something to show again. The storefront then drops the space around it: a section holding only that block, or an inline block's wrapper, takes no room. Don't render an empty box.

**Inline blocks** render as the same element among the section's blocks, with no section, container or padding around them. Size to the content: take the width given (a product's info column may be under 300 px), no fixed height, no outer margin, text styles from the theme tokens.

### Suggesting a position

**A storefront never places an app's block by itself**: installing an app changes no page. A block can declare where it usually goes with `position`, and the merchant adds it there with one click, then reviews it and publishes. In Wave the editor offers it on a card ("My app can add “Packages” to your Home page", with **Add** and **Not now**), and the app can link to `https://<store>.swell.store/admin/storefronts/<storefront id>/editor?add=<app>:<block>` (the app's slug and the block's `id`), which adds the block to the draft at its position as one undoable change. Suggest a position for any block that has an obvious place; the app's setup screen or docs can show the link.

```json
{ "id": "size_guide", "label": "Size guide", "pages": ["product"], "placements": ["inline"],
  "position": { "page": "product", "section": "main", "after": "product_price" } }
```

| Key | Rule |
| --- | --- |
| `page` | Required: one page type from the block's `pages`. |
| `after`, `before` | Optional, at most one: a section type (`^[a-z][a-z0-9_]{0,39}$`), or `"main"`. The block goes right after or before the first section of that type; without one, or when the page has none, at the end of the page's own sections (never in the header or footer). |
| `section` | Optional, only for a block whose `placements` include `"inline"`, and required for an inline-only one: the type of the section the block goes inside, or `"main"`. `after` and `before` then name a block type inside that section; without one the block goes last. When that section takes no app blocks, a block that may also be a section goes right after it; an inline-only block isn't added. |

No other keys. **`swell app push` refuses a bad `position`**, naming the problem; a storefront reads it leniently, ignoring a bad one and keeping the block. A position is a hint: when the page lacks the named section, a section-level block goes at the end of the page and an inline block isn't added.

**Name `"main"`, not a theme's section type, on product pages.** Section types differ between themes (one theme's product section is `product_details`, another's `product_overview`), so a type works only in themes that have it. `"main"` is the page's main section, the first of its template's own sections that accepts app blocks; in Wave's themes the product section accepts them, so `"main"` works in every theme on `product`. Use `{ "page": "product", "after": "main" }` for a section-level block below the product, and `{ "page": "product", "section": "main", "after": "product_price" }` for an inline one (name a core block most themes keep, such as `product_price`; when the section lacks it, the block goes last). On other pages name the core section type for the job, which Wave's themes keep (`account_view`, `cart_items`, `cart_summary`), or leave `after`, `before` and `section` out. A block for the account column or the cart summary declares `"placements": ["section", "inline"]` and `{ "page": "account", "section": "account_view" }` or `{ "page": "cart", "section": "cart_summary" }`: it goes inside the section where the theme takes app blocks, else right after it.

**A block that repeats a theme feature declares no position.** Themes already show a product's rating (through `storefront.product_rating`, `data-and-pages.md`), so a rating block with a position would be added twice. Leave the position out and let the merchant place it.

## The block script

Loaded at most once per page, on pages that hold one of its script blocks or may show one in the cart drawer. It registers its blocks and never searches the page:

```javascript
(window.SwellAppBlocks = window.SwellAppBlocks || []).push({
  app: 'my_app',
  blocks: {
    packages: {
      mount(element, context) {
        const root = element.shadowRoot || element.attachShadow({ mode: 'open' });
        // render into root with context.props
        return () => root.replaceChildren();   // optional cleanup, called when the element leaves the page
      },
    },
  },
});
```

- `mount` runs for every placed element of the block, now and added later (the cart drawer). Load order doesn't matter. When the props change, the storefront cleans up and mounts again; it never mounts an element twice. **Don't search the page or run a `MutationObserver`** to find elements: register and let the storefront mount them, or blocks render twice or miss the cart drawer.
- `context` (a storefront that doesn't support a field leaves it out: **check each before using it**):

  | Field | Value |
  | --- | --- |
  | `props`, `app`, `block` | The saved settings and the ids |
  | `storefront` | `{storeId, storefrontId, locale, currency?, mode}`. `mode` is `live`, `preview`, or `editor` when the editor runs the block; treat an unknown one as `preview`. `locale` is the page's language (BCP 47), the store's default in the editor. `currency` is absent when it's the store's own |
  | `proxy` | `/.swell/apps/<app>` |
  | `page` | `{type, id?}`: the record's id on a product, category, content page or blog post; `{type: "cart", drawer: true}` in the drawer. Account and app pages carry more (below) |
  | `href(path)` | A root path (query and hash allowed) under the page's language prefix: `/es/account/orders` on a Spanish page. Throws a `TypeError` for anything else (`//`, a backslash, `.` or `..` segments, control characters) |
  | `text`, `t(key, values?)` | The app's words for the page's language ("App words" below) |
  | `data` | Only on the body block of an app page with a `block` (`data-and-pages.md`): the primary source's answer, `{status: "ok", value}` |
  | `sample` | Only when the editor runs the block, for a block that declares `sample` |
  | `cart` | `{add, setPoNumber, open, count}` ("The cart" below), on live and draft pages only |

  A component block doesn't get `href`, `text`, `t`, `data` or `sample` yet.
- Touch only your own elements: render into a shadow root (styles in `adoptedStyleSheets`), no global CSS, no globals but `SwellAppBlocks`, no reading other parts of the page. Every shopper downloads the script: keep it small and load heavy parts (a checkout SDK, a calendar) when the shopper interacts.
- Theme values reach the block as CSS custom properties (use each with a fallback): `--swell-color-text`, `--swell-color-muted`, `--swell-color-background`, `--swell-color-surface`, `--swell-color-accent`, `--swell-color-on-accent`, `--swell-color-border`, `--swell-font-body`, `--swell-font-heading`, `--swell-radius`, `--swell-space`.
  They follow the theme's colors where the block sits: in a section or card with colors of its own, the block gets those. Read colors only from these properties, never fixed values.
- **Heading**: a block that draws its own heading declares a boolean prop `show_heading` (default `true`). When it's `false`, draw no visible heading and keep the name as the block's accessible label (`aria-label`). A theme turns it off when it places the block under a heading of its own, so the page doesn't show two.
- **Loading**: a block that waits for data shows at once a skeleton shaped like what it will show (bars for its heading and lines, the outlines of its tiles or table rows), not "Loading…" text or a lone spinner, so the page doesn't jump when the data arrives. Draw it in the text color at low opacity (`color-mix(in srgb, var(--swell-color-text, #1a1a1a) 9%, transparent)`) so it suits light and dark sections, pulse it gently, and stop the pulse under `prefers-reduced-motion: reduce`. Give it `role="status"` and visually hidden text from the app's words (such as `t('loading')`) for screen readers, and leave that role off the content that replaces it.
- **Fonts**: a script block uses the theme's fonts (`--swell-font-body`, `--swell-font-heading`). Wave serves a storefront's fonts from its own origin and its CSP allows no other font host, so a block's own web fonts (Google Fonts included) don't load. A component block, in its own frame, may load fonts from its app's origin.
- Swell caches frontend files by URL: a changed script needs a new URL, which `"integrity": "auto"` handles.
- **Performance**: a block must not lower the page's Lighthouse performance score by more than 10 points.
- Scripts on a page share it: the registry doesn't isolate apps from each other. A block that must be isolated is a component block.

### Account and app pages

- **Account pages**: `page` is `{type: "account", view, id?, number?}`, `view` one of `overview`, `orders`, `order`, `addresses`, `subscriptions`, `subscription`, or on the sign-in page `login`, `signup`, `recover`, `reset`. `id` (the order's or subscription's) and `number` (the order number the shopper sees) only on `order` and `subscription`, and only when the storefront read that record for the shopper.
- **App pages**: `{type: "app", app, page, params}` (the app's slug, the page's id, its checked params or `{}`). A block's `pages` counts an app page as `content`. The body block of an app page with a `block` also gets `page.body: true` and renders the page's one `h1`.
- Where a gate or sign-in wall shows instead of the page, `page` is only that address's `{type}` (`content` at an app page's address, `account` at an account page's).

### Previews in the editor

The editor may run a block to preview it, with `storefront.mode: "editor"` and `page.sample: true` (an account page is `overview`, or `login` on sign-in, with no `id`). A block that declares `sample` also gets `context.sample` (any JSON, `null` included) and renders from it alone: **no writes and no reads of a shopper's data** (store-wide reads are fine). Live and draft pages never get `sample`. Where the editor doesn't run the block, it shows a placeholder, `sample.height` pixels tall when declared.

```json
"sample": { "source": "packages", "height": 320 }
```

### The cart

`context.cart` adds to the shopper's cart the way a product page does: one frozen object per mount, on live and draft storefront pages only (never in the editor or its preview, never in a component block).

- `add(lines, options?)`: 1–100 lines `{product_id, variant_id?, quantity}` (ids 1–64 of letters, digits, `_`, `-`; whole quantities 1–9999; no other keys). `options.preview`: up to 100 `{name, quantity, options?, image?}` shown while the cart answers (`name`, `options` ≤ 200 characters; `image` https on `cdn.swell.store` or `cdn.schema.io`). The shopper sees what the theme shows after a product page's add (drawer, Added notification or cart page) and the count updates.
- `setPoNumber(value)`: sets the cart's purchase order number.
- Both resolve `{status, count, notice}` once the answer is shown: `status` `ok`, `partial`, `refused` or `error`; `notice` the storefront's code for the message it showed, or `null`. A call that breaks a rule sends nothing and resolves `refused` with `notice` `invalid` (or `po_invalid`). Swell checks the lines again.
- `open()` opens the cart as the cart link does; `count()` is the count the page shows (`0` when empty) or `null`.
- All cart writes on the page go through one queue. A block inside the cart sections is mounted again with the new cart before its own call resolves.

```javascript
mount(element, context) {
  if (!context.cart) return;                       // not on this storefront, or not a live or draft page
  button.onclick = async () => {
    const r = await context.cart.add([{ product_id: productId, quantity: 1 }], { preview: [{ name: 'Starter kit', quantity: 1 }] });
    if (r.status === 'ok') context.cart.open();
  };
}
```

### App words — `storefront.text`

Declare the words blocks show next to `storefront.embeds` (Swell CLI 2.9.52+); merchants change and translate them in the editor (in Wave, an area per app in Store text and Translate):

```json
"text": {
  "default": "en",
  "words": { "add_to_cart": "Add to cart", "items_left": { "one": "{count} item left", "other": "{count} items left" } },
  "notes": { "items_left": "Under the button, when stock is low" },
  "translations": { "es": { "add_to_cart": "Añadir al carrito" } }
}
```

- `default` (required): the BCP 47 language of `words`. `words` (required): 1–400 keys (`^[a-z][a-z0-9_]{0,39}$`), each text of 1–1,000 characters or a plural of `zero`, `one`, `two`, `few`, `many`, `other` (`other` required). `translations`: up to 29 more languages, each some or all of the words; a translation must use exactly its word's `{placeholders}` (`^[a-z][a-z0-9_]{0,29}$`). `notes`: ≤ 300 characters per key. `label`: the area's name (1–80; default the app's name). At most 64 KB; no other keys. Push refuses a `text` that breaks a rule.
- Per word, the page gets the first that exists: the merchant's value in the page's language, the app's translation in it (exact code, then base language), the merchant's value in the store's default language, the app's translation in it, the app's `words`.
- `context.text` is `{key: text | {form: text}}`; `context.t(key, values?)` fills `{name}` from `values` and picks a plural form from `values.count` (`other` without one); a key with no word returns the key. Words are plain text, never HTML, and public.

**Content Security Policy.** On a page with a script block, the storefront adds exactly the script's URL to `script-src` and the declared `connect` and `img` origins. Nothing else loads: a third-party widget's own scripts are refused unless they are bundled into the app's script. On a page with a component block, the installation's frontend origin is added to `frame-src`.

## Component blocks

`"render": "component"` runs one of the app's components in a frame on the app's installation origin. The component is a top-level file in `components/` named by the block's `component`, and **declares no target**: the storefront finds it by name.

```tsx
import type { ComponentProps } from '@swell/apps-sdk/components';
export const config = { description: 'Gift card form' };
export default function GiftCardForm({ params, context, fetch }: ComponentProps) { /* … */ }
```

The block declares its `props` in `swell.json`; the component gets their values as `params`, the storefront and the theme tokens in `context` (`context.tokens`), and calls the app with `fetch`, which carries a storefront component token. When the storefront passes it (`@swell/apps-sdk` 2.2.5+ hosts), `context.page` is the same as a script block's `page`; handle it being absent. The fallback stays under the frame until the component reports ready, then the storefront hides it. An app whose blocks are all component blocks needs no `script`. Components are the `swell-app` skill's `references/components.md`.

- **It needs no frontend.** `props.fetch('/functions/<app_id>/<name>')` calls the app's own route functions, and they need no `route.public`: Swell verifies the component's token and gives the function `req.swellContext` with `surface: 'storefront'` and the signed-in shopper's `accountId`. Leave the route non-public, so nothing but the app's components and secret keys can call it. The shopper's browser holds the token, so check the input and whose record it is, as for any public call.
- **`props.settings` holds the app's public settings** as the merchant saved them. A field that was never saved is missing, even when it declares a `default`: give each one the same fallback in the code.
- **`context.tokens` has the theme values of a script block without their prefix**: `color-text`, `color-muted`, `color-background`, `color-surface`, `color-accent`, `color-on-accent`, `color-border`, `font-body`, `font-heading`, `radius`, `space`. A token the storefront doesn't set is missing. They aren't CSS variables in the frame, and the UI kit doesn't read them: a storefront passes the kit no configuration, so its elements keep their default look until the component sets the kit's variables. `components/lib/use-theme.ts`:

```typescript
import { useLayoutEffect } from 'preact/hooks';

// The kit's variable for each theme value
const KIT_VARIABLES: Record<string, string> = {
  'color-text': '--swell-color-foreground',
  'color-background': '--swell-color-background',
  'color-accent': '--swell-color-accent',
  'color-on-accent': '--swell-button-color-foreground',
  'color-border': '--swell-field-color-border',
  'font-body': '--swell-font-family',
  radius: '--swell-border-radius',
};

export function useTheme(tokens: Record<string, string> = {}) {
  useLayoutEffect(() => {
    for (const [token, variable] of Object.entries(KIT_VARIABLES)) {
      if (tokens[token]) document.documentElement.style.setProperty(variable, tokens[token]);
    }
  }, [tokens]);
}
```

  Call `useTheme(context.tokens)` in the component. The frame doesn't have the page's web fonts: `font-body` falls back to a system font unless the component loads the font.

## Calling the app

**Never keep a list of allowed origins.** Merchants add storefronts, preview hosts and custom domains at any time, and an origin list refuses each new one. Swell tells the app which store and storefront a request came from.

A script block calls the app through the app proxy at `context.proxy`, on the storefront's own origin: no CORS. Swell forwards `/.swell/apps/<app>/<path>` to the app frontend's `/app-api/storefront/<path>` with a signed `Swell-Context` header, the method, query and body, and only the headers `accept`, `accept-language`, `content-type`, `if-none-match`, `idempotency-key` and `x-app-authorization`. Cookies are never forwarded.

```typescript
import { verifySwellContext, isStorefrontRequest } from '@swell/apps-sdk';

export async function GET(request: Request) {
  const context = await verifySwellContext(request.headers);
  if (!isStorefrontRequest(context)) return new Response(null, { status: 403 });
  // context.storeId, context.storefrontId, context.storefrontHost, context.accountId
}
```

The context proves the request came through one of the store's storefronts, not who the shopper is: storefront pages are public. `accountId` says who is signed in (absent for a guest), not what they may see: check that it owns any private data you return. The context has `surface: "storefront"`, `storefrontId`, `storefrontHost`, `accountId`, `mode` and `clientIp`. Send `storefront.locale` in `accept-language` to get answers in the page's language. **Rate-limit on `context.clientIp`** (`@swell/apps-sdk` 2.1.5 has it): behind the proxy the request's own address is Swell's, the same for every shopper. To send the app's own credential, such as a token the app issued its signed-in customer, use `X-App-Authorization`; `Authorization` is read as a Swell key and never reaches the app. A self-hosted frontend also passes `appId` to `verifySwellContext` (the `swell-app` skill's `references/frontend.md`). `public` route functions stay reachable at `/functions/<app_id>/<name>` on the store's addresses. A component block calls with `props.fetch`, which on a storefront carries a `Swell-Component-Token` (from `/.swell/component-token?app=<app>` on the storefront's origin, 10 minutes, refreshed a minute early) that the gateway turns into the same context; that differs from a component mounted on another page with `createComponents`, whose calls are anonymous (`components.md`).

## Testing blocks locally

Run `swell app dev --blocks` (`@swell/cli` 2.9.58) after changing a block's script, component or declaration, and before `swell app push`. It runs the app as `swell app dev` does and serves a local test page, linked in the terminal, that mounts every block with its defaults, with nothing set and with edge values of each prop (longest text, min and max numbers, every select option, real picker records from the test environment), in light and dark themes, on each page type in `pages`, and in a cart drawer it opens and closes; component blocks load in frames on another origin. In CI, or as an agent, run `swell app dev --check` instead: the same page headless in Chrome, then Lighthouse (median of three runs of the page with no block and with each block alone). It implies `--blocks` and `--no-push`, exits 0 when every check passes, 1 when one fails and 2 when the run itself fails (no Chrome, page timeout), and `--report <file>` writes `{ app, checks: [{ id, title, status, detail?, findings? }] }` (`status`: `pass`, `warn`, `fail`, `skip`). It needs Chrome or Chromium (`CHROME_PATH`), `swell login` and the app's dependencies installed (`npm ci`).

| Check (`id`) | A failure means | Fix |
| --- | --- | --- |
| Touches only its own elements (`own-element`) | The block added, removed or changed nodes or attributes outside its element | Render into its own element or shadow root only |
| Adds no global CSS (`global-css`) | New stylesheets on the page | Styles in the shadow root's `adoptedStyleSheets` |
| Adds no globals but SwellAppBlocks (`globals`) | `window.<name>` appeared: usually top-level `function` or `var` in the script | Wrap the script in an IIFE (`swell create block` scaffolds one) |
| Calls only its app and declared origins (`csp`) | A Content Security Policy violation | Add the origin to `connect` or `img`, or call through the app |
| Renders for every allowed value (`renders`) | `mount` threw, the script registered no block with that id, or a component block didn't load, often because it can't compile (run `npm ci` first) | Handle empty and edge props; install dependencies |
| Uses hidden when it has nothing to show (`hidden`) | The block shows nothing without `hidden`, or sets `hidden` and still takes room | Set `hidden` on the element when there's nothing to show |
| Uses the theme tokens (`theme`) | It looks the same in light and dark themes | Style with the `--swell-*` tokens; in a component block, with `context.tokens` |
| Mounts and cleans up in a cart drawer (`drawer`) | No mount in the drawer, the wrong number of mounts or cleanups, or a frame left behind | Register with `SwellAppBlocks` and return a cleanup |
| Backend checks the Swell context (`backend-context`) | The app's backend answered a request without a Swell-Context | Verify the context on every block endpoint. Skipped until a block calls its backend: click one on the page, then Run again |
| Script is small (`script-size`) | Over 150 KB gzipped (a warning over 50 KB) | Load heavy parts when the shopper interacts |
| Costs at most 10 Lighthouse points (`performance`, `--check` only) | The page's score with the block alone is more than 10 points below the page with no block | Defer work and assets until needed |

The page signs its own Swell-Context with a key made for the run, and the app's frontend trusts it only during the run (`SWELL_HEADERS_JWKS_URL`, in a `.dev.vars.swell-blocks` copy of `.dev.vars` removed on exit, or in the frontend's environment). Passing doesn't prove a block works on a real storefront: still place it in the storefront editor on a test store.

## Limits

| Limit | Value |
| --- | --- |
| Apps with embeds per store | 10 |
| Blocks per app | 20 |
| Props per block | 20 |
| Options per select prop | 50 |
| `connect` and `img` origins | 10 each |
| Saved settings per placed block | 4,096 bytes of JSON |

Another storefront app can host embed blocks with the Apps SDK; an app's declaration and block code are the same on every storefront.

## Errors

| Symptom | Cause |
| --- | --- |
| Push refuses the block's `position` | A key other than `page`, `after`, `before` and `section`; both `after` and `before`; a `page` not in the block's `pages`; a `section` on a block that can't be inline; or a type name outside `^[a-z][a-z0-9_]{0,39}$` |
| The app's blocks are missing from the editor's **Add section › Apps** | The declaration broke a rule, so the storefront dropped every block of the app (push and the editor name the rule), or the app isn't installed and active on that store |
| A placed block shows only its fallback on the site | The app is uninstalled or disabled, the page type isn't in `pages`, or the script failed: check the console |
| `Refused to connect` or `Refused to load the image` in the console | A third-party origin missing from `connect` or `img` |
| 403 from the app's own endpoint on a new storefront or domain | The endpoint checks origins instead of `isStorefrontRequest` |
| A block renders twice, or not after the cart drawer opens | The script finds elements itself instead of registering with `SwellAppBlocks` |
| `context.cart`, `href`, `text` or `sample` is `undefined` | The storefront doesn't send it (an older or another storefront, the editor, or a component block): check before use |
| An empty box where a block has nothing to show | Set `hidden` on the element instead of rendering nothing |
