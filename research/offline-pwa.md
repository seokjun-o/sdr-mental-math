# What does a minimal offline PWA on GitHub Pages need?

Research for [#3](https://github.com/seokjun-o/sdr-mental-math/issues/3). Sources checked 2026-12-18. Every claim cites the page it comes from.

## TL;DR

- **Four files make an installable, offline app:** `index.html`, `manifest.webmanifest` (or `.json`), `sw.js` (the service worker), and two PNG icons (192px and 512px). Add an `apple-touch-icon` for iOS.
- **HTTPS comes free** on `*.github.io`.
- **The big GitHub Pages gotcha:** the site lives at `https://<user>.github.io/sdr-mental-math/`, not at `/`. Use **relative paths everywhere** (`./sw.js`, `"start_url": "./"`, `"scope": "./"`). Never use root-absolute paths like `/sw.js`. Those point at `<user>.github.io/sw.js`, which is outside the app.
- **Updates:** users only get a new version when the bytes of `sw.js` change. Bump a `VERSION` constant in `sw.js` on every deploy.
- **iOS:** there is no install prompt (users go Share → Add to Home Screen). The home-screen app's storage is separate from Safari's. It is exempt from Safari's 7-day storage wipe, but it can still be evicted under storage pressure unless `navigator.storage.persist()` is granted. Build our own on-screen number pad and don't use the system keyboard.

## 1. Installability: what browsers require

**Manifest** (Chromium: Chrome, Edge, Samsung Internet). Required members ([MDN: Making PWAs installable](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable), [web.dev: install criteria](https://web.dev/articles/install-criteria)):

- `name` or `short_name`
- `icons`: "must contain a 192px and a 512px icon"
- `start_url`
- `display`: one of `fullscreen`, `standalone`, `minimal-ui`, `window-controls-overlay`
- `prefer_related_applications`: absent or `false`
- `id` is recommended but not required (MDN).

Link it from the page: `<link rel="manifest" href="manifest.webmanifest">` (MDN, same page).

**HTTPS:** "it must be served using the `https` protocol, or from a local development environment using `localhost` or `127.0.0.1`" ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)). Note that `file://` doesn't count, so test with a local server.

**Service worker:** *not* required for installability ("While not a requirement for a PWA to be installable, many PWAs use service workers to provide an offline experience", [MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)). We still need one because offline use is the whole point.

**Chrome's install prompt** (`beforeinstallprompt`) also needs some engagement: at least one tap and about 30 seconds of viewing ([web.dev](https://web.dev/articles/install-criteria)). The event is non-standard ([MDN: BeforeInstallPromptEvent](https://developer.mozilla.org/en-US/docs/Web/API/BeforeInstallPromptEvent)). Safari never fires it, so iOS users need written instructions: "Share → Add to Home Screen".

**iOS specifics:**
- Since iOS 16.4, Safari, Chrome, Edge, Firefox and Orion can all install PWAs from the Share menu. Before that, only Safari could ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)).
- A site with a manifest whose `display` is `standalone` or `fullscreen` becomes a Home Screen web app that opens like an app. Without one it is saved as a bookmark ([WebKit: Web Push for Web Apps on iOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)).
- If both are present, `apple-touch-icon` in the HTML `<head>` "will take precedence over the Manifest-declared icons" (same WebKit post). Provide one (180×180 is the usual size; that number comes from general practice, not from the cited post).

**Android:** only Chrome (on devices with Google services) and Samsung Internet install a real WebAPK. Other browsers add a shortcut badged with the browser's icon ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)).

## 2. GitHub Pages: hosting facts and path/scope gotchas

- A project site's URL is `https://<owner>.github.io/<repositoryname>` ([GitHub Docs: About Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)). Ours is `https://seokjun-o.github.io/sdr-mental-math/`.
- `github.io` sites created after June 15, 2016 "are served over HTTPS automatically". Tick "Enforce HTTPS" in Settings → Pages to redirect HTTP to HTTPS ([GitHub Docs: HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)).
- Limits: 1 GB site, 100 GB/month soft bandwidth, 10-minute deploy timeout ([GitHub Docs: limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)). These don't matter for us.
- **You can't set custom response headers** (the docs offer no header configuration). That rules out `Service-Worker-Allowed`, so a service worker's scope can never be wider than the folder `sw.js` sits in.
- **Cache header:** GitHub Pages responds with `cache-control: max-age=600` (10 minutes). Verified with `curl -sI https://pages.github.com/` on 2026-12-18; GitHub doesn't document it. Since Chrome 68, update checks for the service worker script skip the HTTP cache by default (`updateViaCache: 'imports'`), so this header doesn't delay SW updates ([Chrome: Fresher service workers](https://developer.chrome.com/blog/fresher-sw)). It can still make a *browser tab* show files up to 10 minutes old right after a deploy.

### Scope rules that bite at `/<repo>/`

- **Service worker scope:** the default is "the directory where the service worker script is located". A worker "can't have a scope broader than its own location, unless the server specifies… `Service-Worker-Allowed`" ([MDN: register()](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/register)). A relative script URL resolves against the page that calls `register()` (same page). **So put `sw.js` next to `index.html` in the site root folder and register it with `navigator.serviceWorker.register('./sw.js')`.** Its scope then becomes `/sdr-mental-math/` automatically. `register('/sw.js')` would point at `seokjun-o.github.io/sw.js` and fail with a 404.
- **Manifest `start_url` and `scope`** resolve "against the manifest file's URL" ([MDN: start_url](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/start_url), [MDN: scope](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/scope)). With the manifest in the same folder, `"start_url": "./"` and `"scope": "./"` both resolve to `/sdr-mental-math/`.
- "The `scope` is invalid if `start_url` is not a subset of the `scope` URL". Scope matching is a plain string prefix, so keep the trailing slash ([MDN: scope](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/scope)).
- Pages outside the scope open with browser UI such as the URL bar (same page). Keep everything inside `/sdr-mental-math/`.
- **Inside `sw.js`, list the files to cache as relative paths** (`'./'`, `'./index.html'`, `'./app.js'`). They resolve against the SW's own URL. This is the pattern MDN's tutorial uses ([MDN: CycleTracker service workers](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers)).

## 3. Minimum file checklist

```
/ (repo root or /docs, whichever Pages publishes)
├── index.html              <link rel="manifest" href="manifest.webmanifest">
│                           <link rel="apple-touch-icon" href="icons/apple-touch-icon.png">
│                           <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
│                           <script> if ('serviceWorker' in navigator) navigator.serviceWorker.register('./sw.js'); </script>
├── manifest.webmanifest
├── sw.js                   (must sit at the same level as index.html)
├── app.js, style.css       (everything the app needs, listed in sw.js's precache list)
└── icons/icon-192.png, icons/icon-512.png, icons/apple-touch-icon.png
```

Minimal `manifest.webmanifest`:

```json
{
  "name": "SDR Mental Math",
  "short_name": "SDR Maths",
  "id": "./",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#ffffff",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

Minimal `sw.js` shape (adapted from [MDN CycleTracker](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers)):

- `const VERSION = "v1"; const CACHE = "sdr-" + VERSION;` plus a list of relative asset paths.
- `install` event: `event.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS)))`. Make sure the promise is **awaited or returned**: MDN's tutorial code forgets to await `addAll`.
- `activate` event: delete every cache whose name isn't `CACHE`, then call `clients.claim()`.
- `fetch` event: serve from the cache first and fall back to the network. For navigations, serve the cached `./`.
- Don't put `sw.js` itself in the precache list (MDN).

### Updating (the step everyone forgets)

- "the only way to inform the browser that there are updated files to be retrieved is for there to be a change in the service worker". Bump `VERSION` on every release, or "no one who has already installed your app… will ever get to see your changes" ([MDN CycleTracker](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers)).
- Keep the filename `sw.js` fixed. Updates are found by a byte comparison of that file ([web.dev: Service workers](https://web.dev/learn/pwa/service-workers)).
- A new worker "waits to activate until the old service worker no longer controls any clients". "Refreshing a page or reopening the PWA won't make the new service worker take control" (same page). In practice a phone user may need to close and reopen the app, sometimes twice, before they see the new version. `self.skipWaiting()` can shorten this (not covered by the cited page).

## 4. iOS Safari limitations that matter for a one-handed drill app

### Storage and eviction (where scores and history live)

- WebKit's "7-day cap" deletes script-writable storage (IndexedDB, LocalStorage, service worker registrations and cache) after 7 days of Safari use without interaction with the site. **The first-party domain of a Home Screen web app is exempt**, and its data "is kept isolated from Safari" ([WebKit: Tracking Prevention](https://webkit.org/tracking-prevention/); also [WebKit blog 10218](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/): "We do not expect the first-party in such a web application to have its website data deleted").
- **Consequence:** progress made in the Safari tab does not carry over to the installed app, and the reverse is also true. Tell the user to install first and then use only the home-screen icon. (The open WebKit bug [181849](https://bugs.webkit.org/show_bug.cgi?id=181849) tracks the same separation.)
- Separately, all origins are "best-effort" by default. They can be evicted least-recently-used first when the system runs short of storage or when a site goes unused. Calling `navigator.storage.persist()` asks for persistent mode, which WebKit grants "based on heuristics like whether the website is opened as a Home Screen Web App". The quota is large: up to 60% of disk for browser apps, and the same in standalone mode ([WebKit: Updates to Storage Policy](https://webkit.org/blog/14403/updates-to-storage-policy/)).
- **Recommendation:** store progress in IndexedDB or localStorage, call `navigator.storage.persist()` on first launch in standalone mode, and consider a simple "export progress" (copy JSON) as a backup. Progress data is tiny, so quota is not a concern.

### Install and standalone quirks

- There is no install prompt event on iOS (`beforeinstallprompt` is non-standard and not in Safari, [MDN](https://developer.mozilla.org/en-US/docs/Web/API/BeforeInstallPromptEvent)). Show a one-time "Share → Add to Home Screen" hint instead.
- Standalone apps run under notches and home indicators. Add `viewport-fit=cover` and pad the number pad with `env(safe-area-inset-bottom)` so the bottom row of keys isn't covered by the home bar ([MDN: env()](https://developer.mozilla.org/en-US/docs/Web/CSS/env); the `viewport-fit=cover` requirement comes from general practice and should be verified on a device).

### Keyboard vs custom number pad

- The system keyboard covers about half the screen. Its layout varies by browser, it may or may not have a minus key (`inputmode="numeric"`: "Devices may or may not show a minus key"), and it has no decimal key unless `inputmode="decimal"` is set ([MDN: inputmode](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode)).
- **Recommendation: build our own big on-screen number pad from `<button>`s** and don't focus a text input at all. This gives a fixed, thumb-reachable layout and the `.`, `%` and `-` keys our SDR maths needs. If an input field is needed for display, `inputmode="none"` gives "No virtual keyboard. For when the page implements its own keyboard input control" (same page).
- Set `touch-action: manipulation` on the pad. It disables double-tap-to-zoom, which "removes the need for browsers to delay the generation of click events", so fast repeated taps register immediately and don't zoom the page ([MDN: touch-action](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action)).

## Open / unverified

- The 10-minute `max-age` is observed, not documented by GitHub.
- Whether iOS actually grants `persist()` to our installed app needs testing on a real device (`navigator.storage.persisted()`).
- How long the update delay lasts on iOS standalone apps needs testing on a device after the first deploy.
