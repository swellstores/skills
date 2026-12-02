# OAuth connections

A provider allows a fixed list of redirect URLs, but every store has its own address. Swell gives the app **one callback URL for every store** and passes the provider's redirect to the app's callback function in the store and environment that started the connection. The app exchanges the code for a token and saves it in that installation's settings.

Needs `@swell/cli` 2.9.43 and `@swell/app-types` 1.4.1. The developer's client secret is an app secret and the merchant's token a `secret` settings field: `references/settings.md`.

## The flow

1. **After the first `swell app push`, register the URL from `swell app info` → `OAuth callback`.** It has the form `https://swell.store/integration/api/apps/<app record id>/oauth/callback`. The same app record shares one URL across stores, test and live.
2. **A Connect button in the dashboard calls the app's start route**, which calls `req.oauth.start()` and returns the provider's authorization URL.
3. **The dashboard tab goes to the provider**, and after approval to Swell's callback URL with `code` and `state`.
4. **Swell calls the app's callback function** in the store and environment that started the connection. It exchanges the code, saves the token and says where the merchant goes next.

## Start route

```ts
// functions/connect.ts
export const config: SwellConfig = { route: { methods: ['post'] } };

export default async function (req: SwellRequest) {
  const ctx = req.swellContext;
  if (!(ctx?.surface === 'admin' && ctx.storeUser)) {
    throw new SwellError('Open Connect in the dashboard', { status: 403 });
  }
  const clientId = req.appSecrets.CLIENT_ID;
  if (!clientId) {
    throw new SwellError('CLIENT_ID is not set: swell app secret set CLIENT_ID', { status: 500 });
  }

  const { state, redirectUri } = await req.oauth.start({ callback: 'connected' });

  const url = new URL('https://provider.example/oauth/authorize');
  url.searchParams.set('response_type', 'code');
  url.searchParams.set('client_id', clientId);
  url.searchParams.set('state', state);
  url.searchParams.set('redirect_uri', redirectUri);
  return { url: url.href };
}
```

- **Never make this route `public`.** The state isn't tied to who started the flow, so a shopper who could start it would link their own provider account to the store. Without `public` the route answers the app's own components, and the check above admits only a signed-in store user.
- **`callback`** names an enabled route deployed in the calling store environment that accepts GET. A missing, disabled or POST-only route makes `start()` fail with HTTP 400 `oauth_callback_invalid`.
- **`state`** is opaque, works once and expires after 10 minutes (`expiresAt`). Swell keeps the store, environment and installation behind it, and an uninstall ends a connection in progress.
- **`data`** (optional, JSON up to 2,048 bytes) stays on Swell and comes back to the callback. Use it for a PKCE `code_verifier`.

## Connect button

The button is an app component (`references/components.md`), for example a `"type": "component"` field in a settings file, so the app needs no frontend. A function action can't start the flow: it can only answer with a message.

```tsx
const res = await props.fetch('/functions/<app_id>/connect', { method: 'POST' });
const { url } = await res.json();
window.open(url, '_top'); // the whole dashboard tab goes to the provider
```

- **Open the URL in the top window.** The provider's page can't run inside the dashboard or the component's frame.
- **Also render a "Continue to provider" link with `target="_top"`.** The browser allows the navigation only right after a click, and blocks it when the route answers too late.
- **Return connection status from a route guarded like the start route.** `props.settings` contains public fields only. A settings-field component also receives the edited record in `props.context.record`, which can include the token.

## Callback function

The example saves into a `connection` settings group: `settings/connection.json` with `access_token` as a `"type": "secret"` field and `last_error` as text.

```ts
// functions/connected.ts
export const config: SwellConfig = { route: { methods: ['get'] } };

export default async function (req: SwellRequest): Promise<SwellOAuthCallbackResult> {
  const callback = req.oauth.callback;
  if (!callback) {
    throw new SwellError('Not an OAuth callback', { status: 400 });
  }

  // Save the result and send the merchant back to the app's settings
  const finish = async (connection: Record<string, unknown>) => {
    await req.swell.put(`/settings/${req.appId}`, { connection });
    const url = new URL(req.app.admin_url);
    url.searchParams.set('tab', 'settings');
    return { redirect: url.href };
  };

  const { code, error } = callback.params;
  if (!code) {
    return finish({ last_error: error === 'access_denied' ? 'access_denied' : 'no_code' });
  }
  const { CLIENT_ID, CLIENT_SECRET } = req.appSecrets;
  if (!CLIENT_ID || !CLIENT_SECRET) {
    console.error('CLIENT_ID or CLIENT_SECRET is not set: swell app secret set');
    return finish({ last_error: 'app_not_configured' });
  }

  const res = await fetch('https://provider.example/oauth/token', {
    method: 'POST',
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code,
      redirect_uri: callback.redirectUri,
      client_id: CLIENT_ID,
      client_secret: CLIENT_SECRET,
    }),
  });
  const token = res.ok ? await res.json() : null;
  if (!token?.access_token) {
    console.error('Token exchange failed', res.status);
    return finish({ last_error: 'token_exchange_failed' });
  }
  return finish({ access_token: token.access_token, last_error: null });
}
```

- **Read provider values from `req.oauth.callback.params`.** The relay puts query and form values there as strings and sends an empty request query and body. Ordinary Swell calls have `callback: null`. Treat `params` and `data` as untrusted until the provider accepts the exchange.
- **Swell always calls it with GET**, so the function needs a default export or a `get` export. A module with only a `post` export fails on every redirect, after the state is spent.
- **Send `redirectUri` in the token request**: most providers check it again there.
- **`{ redirect }`** takes an absolute URL under the app's dashboard page (`req.app.admin_url`) or the app's frontend in the same store. Any other, or none, opens the app's dashboard page.
- **A callback that throws or answers 400 or more** shows the merchant "Connection not finished", and so does an expired or used state. The merchant starts again with Connect.
- **Don't log `req.oauth.callback` or the provider's answer.** They hold the code and the token, and store staff can read function logs.
- **Refreshing the token and clearing it on disconnect are the app's job.** The token is a setting, so any function or workflow of the app reads it with `settings()`. It survives a reinstall unless the merchant clears the app's settings when uninstalling.

## Local development and tests

Even during `swell app dev`, the callback runs on Swell. Push before testing Connect. Local functions read the saved token with `req.swell.settings()`.

For a start-route test, pass `appSecrets.CLIENT_ID` and a mock `oauth.start` returning `{ state, redirectUri, expiresAt }` to `createMockRequest()`. Assign a signed-in admin context to the returned `req.swellContext` before calling the handler.

```ts
// test/unit/connected.test.ts
import { afterEach, expect, it, vi } from 'vitest';
import connected from '../../functions/connected';
import { createMockRequest } from '../helpers/mock-request';

afterEach(() => { vi.restoreAllMocks(); });
it('stores the merchant token and returns to settings', async () => {
  const put = vi.fn();
  const req = createMockRequest({
    method: 'GET', swell: { put }, appSecrets: { CLIENT_ID: 'id', CLIENT_SECRET: 'secret' },
    oauth: { callback: { name: 'connected', params: { code: 'code' }, data: null, redirectUri: 'https://example.com/callback' } },
  });
  req.app = { admin_url: 'https://example.com/admin/app', frontend_url: '' };
  vi.spyOn(globalThis, 'fetch').mockResolvedValueOnce(Response.json({ access_token: 'token' }));
  expect(await connected(req)).toEqual({ redirect: req.app.admin_url + '?tab=settings' });
  expect(put).toHaveBeenCalledWith(`/settings/${req.appId}`, { connection: { access_token: 'token', last_error: null } });
});
```
