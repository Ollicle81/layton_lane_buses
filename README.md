# Layton Lane buses

Live arrival rings for the 27, 33 and 34 buses on Layton Lane, Rawdon.

- `index.html` — main display
- `tv.html` — version for old TV browsers
- `nearby.html` — uses your location. Tap **Home**, **Town** or **Elsewhere** (search a place or postcode) and it shows the best 2–3 buses that will get you there: which stop, how far to walk, when to leave and when the bus comes. **Any bus** shows everything at the nearest stop. Peacock colours.

## Cloudflare Worker for nearby.html

`nearby.html` needs the worker to allow stop lookups and service pages (used to check which way each bus is going). Paste this over the worker code and Deploy:

```js
export default {
  async fetch(req) {
    const cors = {'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'GET, OPTIONS', 'Access-Control-Allow-Headers': '*'};
    if (req.method === 'OPTIONS') return new Response(null, {headers: cors});
    let t;
    try { t = new URL(new URL(req.url).searchParams.get('url')); } catch { return new Response('Bad url', {status: 400, headers: cors}); }
    const p = t.pathname;
    const ok = t.protocol === 'https:' && t.hostname === 'bustimes.org' &&
      (p.startsWith('/stops/') || p === '/stops.json' || p === '/vehicles.json' || p.startsWith('/services/'));
    if (!ok) return new Response('Not allowed', {status: 403, headers: cors});
    const ttl = p.startsWith('/services/') ? 3600 : 15;
    const r = await fetch(t, {headers: {'User-Agent': 'layton-lane-buses/1.0 (personal display)'}, cf: {cacheTtl: ttl, cacheEverything: true}});
    return new Response(r.body, {status: r.status, headers: {...cors, 'Content-Type': r.headers.get('Content-Type') || 'text/plain'}});
  }
};
```
