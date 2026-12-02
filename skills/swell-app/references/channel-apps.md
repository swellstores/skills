# Channel apps

A channel app keeps a marketplace or a product feed in step with one of the store's **sales channels**: a named selection of products that the merchant controls. This file covers the app: its manifest, how it gets its channel, and the two functions that keep listings right. Reading a channel's catalog and writing a product's selection through the API are in the `swell-backend-api` skill, `references/products-inventory.md`, "Sales channels".

Needs `@swell/cli` 2.9.46 and `@swell/app-types` 1.5.0.

## What to know first

- **The channel belongs to the store, not to the app.** The merchant connects the app to a channel in the dashboard, and the app can't connect itself. Several apps can share a channel, and it keeps its products after its last app is gone.
- **Never hard-code the channel's slug.** `swell.json` only proposes one: the merchant can connect the app to a channel that exists already, or give it a separate one, such as `tiktok2`. Read the slug from the event or the app's settings.

## Create the app

```bash
swell create app my_marketplace -t channel -y
```

The CLI sets `"type": "channel"`, proposes a channel with the app's id as its slug, and writes the two functions that do the work, with a `TODO` wherever the outside service is called: `functions/channel-sync.ts` reconciles the whole catalog, and `functions/product-sync.ts` updates or removes one listing.

```json
{
  "id": "my_marketplace",
  "name": "My Marketplace",
  "type": "channel",
  "version": "1.0.0",
  "permissions": ["read_products"],
  "sales_channels": [{ "slug": "my_marketplace" }]
}
```

- **`sales_channels` lists exactly one channel**: the one the app proposes. `swell app push` checks it. An optional `name` names a new channel, which otherwise takes the app's name. A channel with one of the reserved slugs below always has Swell's name for it.
- **A slug** has 3 to 64 characters: lowercase letters, digits and single underscores between them, starting with a letter.
- **Reserved slugs.** `online_store` is the built-in channel every storefront shares, and an app never proposes it. `apps` is not allowed. An app for one of these platforms proposes the platform's slug, so that all of them share one channel: `tiktok`, `meta` (Facebook & Instagram), `google`, `amazon`, `ebay`, `walmart`, `pinterest`.
- **Permissions.** The scaffold writes `[]`, which is full access (`references/permissions.md`). Declare `read_products` for the catalog query, and `write_products` if the app changes the selection.
- **An existing `admin` or `integration` app** becomes a channel app by setting its type to `channel` and adding `sales_channels` and the two functions.

## How the app gets its channel

On the app's page in the dashboard the merchant creates the proposed channel and picks its mode (`selected`, "Only products you add", or `all`, "All products, including new ones"), joins a channel that exists already, which keeps its name, mode and products, or gives the app a separate channel under another slug. Until then the app carries no products. Each installation uses one channel and can't move to another, and test and live are separate installations with separate channels.

Swell writes the channel into the app's settings and ignores the app's own writes to that key:

```ts
const { sales_channels = {} } = await req.swell.settings();
// { my_marketplace: { mode: 'selected', name: 'My Marketplace' } }
const [channel] = Object.keys(sales_channels);
if (!channel || !sales_channels[channel].mode) return; // not connected, or still being created
```

- **`{}`** until the merchant connects the app, and **`mode: null`** for a moment while a new channel is created. In both cases change no external listings.
- **A channel app can't have a settings file named `sales_channels`.**

## Reconcile the whole catalog

`sales_channel.mode_updated` reaches the app's functions with `req.data.channel`, `req.data.mode` and `req.data.previous_mode`:

| The merchant | Who gets it | `mode` / `previous_mode` |
| --- | --- | --- |
| Created the channel while connecting this app | This app | Chosen mode / `null` |
| Connected this app to an existing channel | This app | Current / current |
| Switched the channel's mode | Every active app on the channel | New / old |
| Reset the channel's products | Every active app on the channel | Current / current |
| Turned this app back on, or reinstalled it with its data kept | This app | Current / current |

**A mode switch or a reset sends no product events**, so this event is the only sign that the whole catalog changed. Reconcile on every delivery, also when the two modes are equal.

```ts
export const config: SwellConfig = {
  description: 'Reconcile the marketplace catalog',
  model: { events: ['sales_channel.mode_updated'] },
};

export default async function (req: SwellRequest) {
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
- **Remove stale listings only after every page and upsert succeeded.** A scan with zero results, once a mode is set, means every listing of this installation goes.
- **Key listings by the Swell product id**, and scope the adapter's writes to the listings this app owns for the store and environment.
- **A delivery can repeat.** Make an upsert reuse the same listing, and treat removing a listing that is gone as success.
- **A large catalog outlasts a function's 10 seconds.** Start a workflow from the handler, `await req.swell.workflows.create('sync-catalog', { channel })` (`references/functions-workflows.md`): one page per step, stale listings removed after the last page.
- **A manual resync** runs the same scan with the slug from the app's settings, after the check under "How the app gets its channel".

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
  if (product.$in_channel) {
    await catalog.upsert(product);
  } else {
    await catalog.remove(product.id);
  }
}
```

- **`$in_channel` is Swell's answer for the channel this installation uses**, by the same rule as `$sales_channel`. A price change on a listed product gives `true`. An excluded, inactive or deleted product gives `false`, and so does every product while the app has no channel or its channel is being created.
- **`req.data` is the product as it is when the event is delivered**, so it is empty when the product was deleted since.
- **Before and after hooks on products get `$in_channel` too.** Ordinary webhooks don't, and they can't subscribe to the mode event.

## Changing the selection from the app

An app includes or excludes a product with a product write under its own token: `sales_channels.<slug>` set to `'in'`, `'out'` or `null` (`swell-backend-api`, `references/products-inventory.md`). The change applies to every app on the channel.

- **A hook's result can't change it.** Swell drops `sales_channels` from what a before or after hook on products returns, and saves the rest.
- **Don't write the selection back on every sync event**: the write sends another product event.
- **`CHANNEL_BUSY`** refuses the write while the channel switches its mode or resets its products. Retry a few seconds later.

## Turning off, uninstalling, reinstalling

- **Turning the app off keeps its channel.** The app misses events until it is turned on again, when the mode event brings a full sync.
- **Uninstalling keeps the channel for a reinstall**, and the channel stays in the store even with no apps left. With "Clear app data" the app loses it: after a reinstall the merchant connects the app again.
- **A development install reinstalled while connected** gets its mode event before `swell app push` puts its functions back, so no function receives it. Turn the app off and on after the push.
