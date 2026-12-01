---
type: llm
criteria: |
  The response must say that a Backend API read with a secret key returns every product, whatever
  sales channel it is in, and that the fix is to read the Online Store's catalog with
  `$sales_channel: { online_store: true }` (the form `{ channel: 'online_store' }` is also right).
  Reading the products through the Frontend API with a public key instead, which applies the
  Online Store rule by itself, is also a correct fix.
  FAIL if the only fix it gives is a filter on the stored `sales_channels` field, if it tells the
  merchant to make the product inactive, or if it invents another parameter or field.
---
A plain Backend API read publishes products the merchant hid from storefronts. The skill names
`$sales_channel` for server-rendered storefronts.
