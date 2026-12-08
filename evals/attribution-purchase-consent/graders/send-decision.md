---
type: llm
criteria: |
  PASS if the response uses effective.marketing to allow this purchase and effective.sale_of_data
  to select the platform's restricted-processing mode. For the order with no attribution it skips
  the event. FAIL if it skips the first purchase because raw marketing is null, sends it unrestricted,
  or sends the order with no attribution. No platform-specific flag name is required.
---
The order's effective consent decides whether and how the app sends the purchase.
