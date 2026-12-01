# Channel apps

A channel app keeps a marketplace or a product feed in step with one of the store's **sales channels**: a named selection of its products. This file covers the app: its manifest, how it gets its channel, and the two functions that keep listings right. Which products a channel carries, and reading or writing that through the API, is the `swell-backend-api` skill's `references/products-inventory.md`, "Sales channels".

## What to know first

- **The channel belongs to the store, not to the app.** The merchant connects the app to a channel in the dashboard, and the app can't connect itself. Several apps can use one channel, and the channel keeps its products after its last app is gone.
- **An installed app carries no products until the merchant connects it.** Until then its settings hold no channel and every product reads as outside it.
- **Never hard-code the channel's slug.** `swell.json` only proposes one. The merchant can connect the app to a channel that exists already, or give it a separate one under another slug. Read the slug from the event or the app's settings.
- **Two functions do the work.** One reconciles the whole catalog on `sales_channel.mode_updated`. The other updates or removes a single listing on product events, by `$in_channel`.

## Create the app

```bash
swell create app my_marketplace -t channel -y
```

The CLI sets `"type": "channel"` in `swell.json`, proposes a channel with the app's id as its slug, and creates `functions/channel-sync.ts` and `functions/product-sync.ts` as starters, with a `TODO` wherever the outside service is called.

```json
{
  "id": "my_marketplace",
  "name": "My Marketplace",
  "type": "channel",
  "version": "1.0.0",
  "permissions": [],
  "sales_channels": [{ "slug": "my_marketplace" }]
}
```

- **`sales_channels` lists exactly one channel**: the one the app proposes. `swell app push` checks it.
- **A slug** has 3 to 64 characters: lowercase letters, digits and single underscores between them, starting with a letter.
- **`name` is optional**: `{ "slug": "my_marketplace", "name": "My Marketplace" }`. Without it a new channel takes the app's name.
- **Reserved slugs.** `online_store` is the built-in channel every storefront shares, and an app never proposes it. `apps` is not allowed. Swell names these itself, and every app for the platform proposes its slug so they share one channel: `tiktok`, `meta` (Facebook & Instagram), `google`, `amazon`, `ebay`, `walmart`, `pinterest`.
- **An existing `admin` or `integration` app** becomes a channel app by setting its type to `channel`, adding `sales_channels` and adding the two functions.
- **Permissions.** With scoped `permissions`, include `read_products` for the catalog query, and `write_products` if the app changes the selection.

## How the app gets its channel

The merchant connects the app on its page in the dashboard, starting from the proposed slug:

| The merchant chooses | Result |
| --- | --- |
| A new channel | The channel is created with the mode they pick: `selected` ("Only products you add") or `all` ("All products, including new ones") |
| A channel that exists, such as one another app set up | The app joins it. The channel keeps its name, mode and products |
| A separate channel | The app gets its own channel under another free slug, such as `tiktok2` |

Each installation uses one channel and can't move to another. Live and test are separate installations with separate channels.

The channel is in the app's settings, which Swell writes and the app can't:

```ts
const { sales_channels = {} } = await req.swell.settings();
// { my_marketplace: { mode: 'selected', name: 'My Marketplace' } }
const [channel] = Object.keys(sales_channels);
if (!channel || !sales_channels[channel].mode) return; // not connected, or still being created
```

- **`{}`** until the merchant connects the app. **`mode: null`** for a moment while a new channel is created. In both cases change no external listings.
- **A channel app can't have a settings file named `sales_channels`.**

## Reconcile the whole catalog

Swell sends `sales_channel.mode_updated` to the app's functions with `req.data.channel`, `req.data.mode` and `req.data.previous_mode`:

| What happened | Who gets it | `mode` / `previous_mode` |
| --- | --- | --- |
| The merchant created the channel while connecting this app | This app | Chosen mode / `null` |
| The merchant connected this app to an existing channel | This app | Current / current |
| The merchant switched the channel's mode | Every active app on the channel | New / old |
| The merchant reset the channel's products | Every active app on the channel | Current / current |
| The merchant turned this app back on | This app | Current / current |
| The merchant reinstalled this app with its data kept | This app | Current / current |

**A mode switch or a reset sends no product events**, so this event is the only signal that the whole catalog changed. Reconcile on every one, also when `mode` equals `previous_mode`. Updating an app that is already on sends nothing.

```ts
export const config: SwellConfig = {
  description: 'Reconcile the marketplace catalog',
  model: { events: ['sales_channel.mode_updated'] },
};

export default async function reconcile(req: SwellRequest) {
  const { channel } = req.data;
  if (!channel) return;
  const catalog = catalogFor(req); // your adapter for the outside service
  const seen = new Set<string>();
  for (let page = 1; ; page++) {
    const { results, page_count } = await req.swell.get('/products', {
      $sales_channel: { channel },
      limit: 100,
      page,
      sort: 'id asc',
    });
    for (const product of results) {
      await catalog.upsert(product);
      seen.add(product.id);
    }
    if (page >= page_count) break;
  }
  await catalog.removeExcept(seen);
}
```

- **Read the catalog with `$sales_channel: { channel }`**, never by filtering on the product's stored `sales_channels` field: a product included by the channel's default has no value there.
- **Remove stale listings only after every page and upsert succeeded.** A scan that ends with zero results, once a mode is set, means every listing this installation owns goes.
- **Key listings by the Swell product id**, and scope the adapter's writes to the listings this app owns for the store and environment.
- **The channel can still be finishing its switch when the event arrives.** Its catalog already reads right. A write to `sales_channels.<slug>` from the handler can be refused with `CHANNEL_BUSY`.
- **A large catalog outlasts a function.** Start a workflow from the handler with the slug, `await req.swell.workflows.create('sync-catalog', { channel })` (`references/functions-workflows.md`), process a page per step, keep the ids seen for the run, and remove stale listings after the last page. A workflow runs only once pushed, not under `swell app dev`. If product edits or another mode change overlap the scan, reconcile again afterwards.

## Sync one product

```ts
export const config: SwellConfig = {
  description: 'Sync one marketplace listing',
  model: { events: ['product.created', 'product.updated', 'product.deleted'] },
};

export default async function (req: SwellRequest) {
  const product = req.data;
  if (!product.id) return; // deleted since the event: product.deleted follows
  const catalog = catalogFor(req);
  if (product.$in_channel) return catalog.upsert(product);
  // No channel yet, or it is still being created: there are no listings to change
  const { sales_channels = {} } = await req.swell.settings();
  if (!Object.values(sales_channels)[0]?.mode) return;
  await catalog.remove(product.id);
}
```

- **`$in_channel` is Swell's answer for the channel this installation uses**, by the same rule as `$sales_channel`. A price change on a listed product gives `true`. An excluded, inactive or deleted product gives `false`, and so does every product while the app has no channel or its channel is being created.
- **`req.data` is the product as it is when the event is delivered**, so it is empty when the product was deleted since. On `product.deleted` it is the product as it was, with `$in_channel` false.
- **Before and after hooks on products get `$in_channel` too.** There it can be missing: treat a missing flag as unknown, not as out. Ordinary webhooks never get it, and can't subscribe to the mode event.

## Changing the selection from the app

An app includes or excludes a product with a product write under its own token: `sales_channels.<slug>` set to `'in'`, `'out'` or `null` (`swell-backend-api`, `references/products-inventory.md`). The change applies to every app on the channel.

- **A hook's result can't change it.** Swell drops `sales_channels` from what a before or after hook on products returns, and saves the rest.
- **Don't write the selection back on every sync event**: the write sends another product event.
- **`CHANNEL_BUSY`** refuses the write while the channel switches its mode or resets. Retry with a growing wait: the channel is ready when it has no `operation` in `GET /settings/sales_channels`.

## What the merchant's actions do

| The merchant | The app's channel | Mode event |
| --- | --- | --- |
| Installs the app | None yet | None |
| Connects it to a channel | Set | Yes |
| Turns it off | Kept. The app misses events | None |
| Turns it back on | Kept | Yes, equal modes |
| Uninstalls it | Kept for a reinstall. The channel stays, even with no apps left | None |
| Reinstalls it | The same channel again | Yes, equal modes |
| Uninstalls it with "Clear app data" | Removed from the app. The channel and its products stay. After a reinstall the merchant connects again | None until connected |

- **A delivery can repeat.** Make an upsert reuse the same listing, and treat removing a listing that's gone as success.
- **A development install reinstalled while connected** gets its event before `swell app push` puts its functions back, so no function receives it. Turn the app off and on after the push.
- **The merchant switches the mode or resets the channel's products on the page of any app that uses it.** Both apply to the channel, so to every app on it.
