---
type: llm
criteria: |
  PASS if a private dashboard start route uses req.oauth.start(), and the deployed callback
  exchanges the code using the shared client secret set with swell app secret set and read from
  req.appSecrets. The callback saves the merchant's token in a secret field of that installation's
  app settings; the later function reads it with req.swell.settings(). Accept equivalent code or prose.
  FAIL if the client secret enters the browser or merchant settings, or one merchant's token is shared across stores.
---
The provider registration belongs to the developer. The authorization belongs to one merchant installation.
