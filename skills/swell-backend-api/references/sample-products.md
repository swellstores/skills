# Sample products

Products for a store that has none yet, so a new storefront or theme has something to show and sell.

**Only for an empty catalog, and only when the user asked for samples or agreed to them.** Add them to the test environment, where `swell api` writes by default; live takes the user's own word for it. Count the active products first: `swell api get '/products?where[active]=true&limit=1'`, field `count`. A store that already has products keeps them as they are.

Choose by what is known about the store:

- **You know what the store sells:** write around six products that fit it, in two or three categories, with prices and short descriptions. Off-theme samples spoil the preview.
- **You don't, or the storefront only needs something to test with:** use the ready set below.

Tag every one `sample`, and say that they are samples to replace or delete.

## The ready set

`assets/sample-products.json`, in this skill's folder, is the body of one `/:batch` request with eight products: a tote, a mug, a notebook, a beanie on sale, a keyring, an apron, a tee with sizes, colors and three pictures, and a hoodie with sizes. The pictures are inside the file. Pass its path without reading it:

```bash
swell api post '/:batch' --body <this skill's folder>/assets/sample-products.json
```

The answer lists the products in the file's order. Check each entry for `errors` and `$error`: one can fail while the others are created. Don't send the file twice, since it would add the products again.

## Removing them

`GET /products?where[tags]=sample&fields=name` lists them. Show the list before deleting, since a merchant may have turned a sample into a real product, then delete each by id.
