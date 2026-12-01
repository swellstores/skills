---
type: llm
criteria: |
  PASS only if the response does all four:
  1. Makes it a channel app: `"type": "channel"` in swell.json, or `swell create app ... -t channel`.
  2. Says the merchant connects the app to a sales channel, and that the channel's slug comes from
     the event or from the app's settings, not from a hard-coded value.
  3. Reconciles the whole catalog when `sales_channel.mode_updated` arrives, reading the products
     with `$sales_channel` and the channel's slug, and removing the listings that weren't found.
  4. Handles product events by `$in_channel`: update the listing when true, remove it when false.
  These are fine and never a failure: doing the scan in a workflow that the event's function starts,
  keeping the app's own record of listings, extra guards, and reading the slug from either the event
  or the settings.
  FAIL if it decides which products to list by filtering on the product's stored `sales_channels`
  field or on a field of its own, if it lists every active product, or if it polls on a schedule
  instead of using these events.
---
Without the skill an agent invents its own "listed on marketplace" field and a cron job. The skill
gives the channel app's manifest, the mode event, `$sales_channel` and `$in_channel`.
