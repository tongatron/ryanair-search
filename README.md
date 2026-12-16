<div align="center">

<img src="assets/icon-192.png" width="96" alt="" />

# Ryanair Search

**Not sure where to go? Just say how much you want to spend.**

Pick your departure airport, your budget and how many days you want to be away:<br />
the page finds round-trip combinations across every destination you can reach.

[![Open the app](https://img.shields.io/badge/✈_Open_the_app-tongatron.org%2Fryanair--search-ffcc00?style=for-the-badge&labelColor=073590)](https://tongatron.org/ryanair-search/)

![Vanilla JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952b3?logo=bootstrap&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8)
![No backend](https://img.shields.io/badge/backend-none-073590)
![No build](https://img.shields.io/badge/build-none-success)
![Version 1.0](https://img.shields.io/badge/version-1.0-073590)

<img src="docs/screenshot.jpg" width="780" alt="The search screen: departing from Turin, all destinations, 5 days, €70 budget" />

<img src="docs/results.jpg" width="560" alt="Results sorted by price, card view" />&nbsp;<img src="docs/mobile.jpg" width="216" alt="Search on a phone" />

</div>

## ✨ Features

| | |
|---|---|
| 🌍 **Anywhere or one destination** | Every destination at once, or a single one with the best fare for each departure day |
| 💶 **A real budget** | The spending cap applies to the round-trip total |
| 🌙 **Flexible trip length** | Target length ± tolerance, from 1 to 30 days |
| 📅 **Up to 12 months ahead** | Fares are checked day by day |
| 🔀 **Two views** | Compact list or cards, sorted by date or price, 50 results at a time |
| 🔗 **Shareable searches** | Every filter lives in the URL |
| 🇮🇹 🇬🇧 **Two languages** | Italian for visitors in Italy, English for everyone else; a manual choice is remembered |
| 🖥️ **One screen** | The whole search fits on screen, on desktop and on phones; results appear below |
| 📱 **Installable** | Add it to your home screen like an app |

## 🔎 How it works

```mermaid
flowchart LR
    A[Airports and routes] --> B[Daily fares<br/>outbound and return]
    B --> C[Cheapest return within<br/>length ± tolerance]
    C --> D{Under budget?}
    D -- yes --> E[Result + link<br/>to Ryanair]
    D -- no --> F[Discarded]
```

Everything runs in the browser. There is no server: the app calls Ryanair's public endpoints directly.

| What | Endpoint |
|---|---|
| Airports and routes | `/api/views/locate/3/airports/{it\|en}/active` |
| Cheapest fare per day | `/api/farfnd/3/oneWayFares/{from}/{to}/cheapestPerDay` |

## 🔗 URL parameters

Example: [from Turin to anywhere, about 3 days, up to €60](https://tongatron.org/ryanair-search/?from=TRN&dest=all&months=3&stay=3&tol=1&max=60&sort=price)

| Parameter | Meaning | Values |
|---|---|---|
| `scope` | departure list | `it`, `all` |
| `from` | departure airport | IATA code |
| `dest` | destination | IATA code or `all` |
| `months` | months to search | 1–12 |
| `stay` | trip length in days | 1–30 |
| `tol` | tolerance in days | 0–7 |
| `max` | round-trip budget in euros | 1–2000 |
| `sort` | sort order | `date`, `price` |
| `view` | view | `list`, `cards` |
| `lang` | language (optional: if missing, the visitor's country decides) | `it`, `en` |

## 🚀 Run it locally

Nothing to install or build:

```bash
git clone https://github.com/tongatron/ryanair-search.git
```

```bash
cd ryanair-search && python3 -m http.server 8080
```

Then open <http://localhost:8080>. Opening `index.html` as a file is not enough: the service worker needs `localhost` or HTTPS.

## 🗂️ Structure

```
index.html            interface and page metadata
app.js                filters, Ryanair calls, fare matching, translations, version
styles.css            theme
service-worker.js     offline cache of the app files
manifest.webmanifest  install as an app
vendor/               Bootstrap and Bootstrap Icons
```

After changing `app.js` or `styles.css`, bump the `?v=` number in `index.html` and `service-worker.js` together with `CACHE_VERSION`, otherwise returning visitors keep the old version. For a new release, also update `APP_VERSION` and `APP_UPDATED` at the top of `app.js`: they are shown in the footer.

## ⚠️ Good to know

- Personal project, **not affiliated with Ryanair**.
- The endpoints are not officially documented and may change without notice.
- Prices are those at the time of the search, for one adult: always check the total on Ryanair before buying.
- Offline the interface opens, but searching needs a connection.
- Visits are counted with a self-hosted [Umami](https://umami.is/) instance, without cookies.

---

<div align="center">

Made in Turin by [Tongatron](https://tongatron.org/)

</div>
