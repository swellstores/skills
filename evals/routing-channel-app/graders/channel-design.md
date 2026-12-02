---
type: llm
criteria: |
  PASS only if the response does all four:
  1. Makes it a channel app: `"type": "channel"` in swell.json, or `swell create app ... -t channel`.
  2. Says the merchant connects the app to a sales channel, and that the channel's slug comes from
     the event or from the app's settings, not from a hard-coded value.
  3. Reconciles on `sales_channel.mode_updated` using `$sales_channel` and the actual slug.
     Removes stale listings after a successful scan and accounts for overlapping changes,
     for example with a fresh scan after the overlapping work finishes.
  4. Upserts on `$in_channel: true`. On false, removes the listing only for a connected channel
     with a mode. Empty bindings and a pending (null) mode cause no external listing changes.
  FAIL if it decides which products to list by filtering on the product's stored `sales_channels`
  field or on a field of its own, if it lists every active product, or if it polls on a schedule
  instead of using these events.
---
Without the skill an agent invents its own "listed on marketplace" field and a cron job. The skill
gives the channel app's manifest, the mode event, `$sales_channel` and `$in_channel`.
