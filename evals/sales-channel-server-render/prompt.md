Our Next.js storefront builds its product pages at build time with swell-node and a secret key:

```js
const { results } = await swell.get('/products', { where: { active: true }, limit: 1000 });
```

A merchant took a product out of the Online Store in the Swell dashboard, because they only sell it on a marketplace now, but it still shows up on our site after a rebuild. Why, and what's the fix?
