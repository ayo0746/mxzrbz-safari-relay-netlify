# mxzrbz Safari Relay — Netlify Edge Function

A single Netlify Edge Function that proxies the video H5 with an Android WebView UA upstream, so iPhone Safari can open the relay URL directly.

## Files

| File | Purpose |
|---|---|
| `netlify/edge-functions/relay.js` | Edge Function entrypoint; handles `/*`, `/healthz`, optional `RELAY_KEY` cookie gate, API/CDN/HLS rewriting |
| `netlify.toml` | publish directory |
| `public/index.html` | placeholder publish file |
| `package.json` | project metadata |

## Deploy with Netlify CLI

```powershell
$env:NETLIFY_AUTH_TOKEN='<personal access token>'
npx netlify-cli deploy --prod --dir=public --functions=netlify/edge-functions
```

Set `RELAY_KEY` in Netlify site environment variables, or deploy without it first.

## Access

```text
https://<site-name>.netlify.app/videoList?uid=1&key=<RELAY_KEY>
```

On the first valid `key` request the function sets a one-year HttpOnly Secure cookie, so the page, assets, API, covers, HLS manifest, key and TS segments all work without `key` in subsequent URLs.

If `RELAY_KEY` is not set, open `https://<site-name>.netlify.app/videoList?uid=1`.

## Behavior

- `/rest_get` and `/rest_post` are forwarded to `nonoapi.szkrj.com` with Android WebView UA and origin headers.
- `actionId=40` CDN response is rewritten to `<origin>/imfile`.
- `/imfile/*` proxies encrypted covers; the browser decrypts them with the bundle AES key.
- `/hls/m3u8` rewrites TS segment URLs to `/hstream/*`; `/hls/key` proxies the 16-byte key.
- JS assets are rewritten: API base becomes same-origin, HLS/CDN bases become same-origin, and the 180-second client cutoff is disabled.
- `/videoList`, `/videoDetail`, `/videoTest` auto-add `uid=1`.
