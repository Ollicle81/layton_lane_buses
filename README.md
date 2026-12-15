# Layton Lane buses

Live arrival rings for the 27, 33 and 34 buses on Layton Lane, Rawdon.

- `index.html` — main display
- `tv.html` — version for old TV browsers
- `nearby.html` — finds the bus stop nearest to you (or all within 300 m) and shows the same rings, in peacock colours. Needs the Cloudflare Worker to allow `/stops.json` (see below).

## Worker change for nearby.html

In the Cloudflare Worker, allow the stops lookup as well as stop pages:

```js
(t.pathname.startsWith('/stops/') || t.pathname === '/stops.json' || t.pathname === '/vehicles.json')
```
