---
type: llm
criteria: |
  The response must say that both can be built in a Wave theme with no script of the theme's own:
  the core `slideshow` section (or a section of the theme's own using ui-kit `Carousel`) for the
  hero, with slides changing every five seconds through its `autoplay` setting, which the merchant
  turns on, and the core `product_carousel` section (or `Carousel`) for the product rows. FAIL if it
  says carousels or timed slides are not possible in Wave, if it proposes a hand-built strip moved
  with CSS `@keyframes`, or if it proposes `onClick`, `setInterval`, `useEffect` or a `script`
  element in section code.
---
Theme sections can't run code in the browser, so a model either declares carousels impossible or
writes event handlers and timers that `swell theme check` refuses. Both are wrong: ui-kit `Carousel`
and the core carousel sections are the route, timed slides included.
