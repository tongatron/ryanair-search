<div align="center">

<img src="assets/icon-192.png" width="96" alt="" />

# Ryanair Search

**Non sai dove andare? Di' quanto vuoi spendere.**

Scegli l'aeroporto di partenza, il budget e quanti giorni vuoi stare via:<br />
la pagina trova le combinazioni andata e ritorno tra tutte le destinazioni raggiungibili.

[![Apri l'app](https://img.shields.io/badge/✈_Apri_l'app-tongatron.org%2Fryanair--search-ffcc00?style=for-the-badge&labelColor=073590)](https://tongatron.org/ryanair-search/)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952b3?logo=bootstrap&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installabile-5a0fc8)
![Senza backend](https://img.shields.io/badge/backend-nessuno-073590)
![Senza build](https://img.shields.io/badge/build-nessuna-success)

<img src="docs/screenshot.jpg" width="780" alt="La schermata di ricerca: partenza da Torino, tutte le destinazioni, 5 giorni, budget 70 €" />

<img src="docs/results.jpg" width="560" alt="I risultati ordinati per prezzo, in vista schede" />&nbsp;<img src="docs/mobile.jpg" width="216" alt="La ricerca su telefono" />

</div>

## ✨ Cosa sa fare

| | |
|---|---|
| 🌍 **Ovunque o una meta precisa** | Tutte le destinazioni insieme, oppure una sola con la migliore offerta per ogni giorno di partenza |
| 💶 **Budget vero** | Il tetto di spesa è sul totale andata + ritorno |
| 🌙 **Durata flessibile** | Durata target ± tolleranza, da 1 a 30 giorni |
| 📅 **Fino a 12 mesi** | Analizza i prezzi giorno per giorno |
| 🔀 **Due viste** | Lista compatta o schede, ordinate per data o per prezzo, 50 risultati alla volta |
| 🔗 **Ricerche condivisibili** | Tutti i filtri stanno nell'indirizzo |
| 🇮🇹 🇬🇧 **Due lingue** | Italiano per chi si collega dall'Italia, inglese per tutti gli altri; la scelta manuale viene ricordata |
| 🖥️ **In una schermata** | La ricerca sta tutta nello schermo, su computer e telefono; i risultati compaiono sotto |
| 📱 **Installabile** | Si aggiunge alla schermata Home come app |

## 🔎 Come funziona

```mermaid
flowchart LR
    A[Aeroporti e rotte] --> B[Prezzi giornalieri<br/>andata e ritorno]
    B --> C[Miglior ritorno entro<br/>durata ± tolleranza]
    C --> D{Sotto il budget?}
    D -- sì --> E[Risultato + link<br/>a Ryanair]
    D -- no --> F[Scartato]
```

Tutto avviene nel browser: non c'è un server, l'app interroga direttamente gli endpoint pubblici di Ryanair:

| Cosa | Endpoint |
|---|---|
| Aeroporti e rotte | `/api/views/locate/3/airports/{it\|en}/active` |
| Prezzo più basso per giorno | `/api/farfnd/3/oneWayFares/{da}/{a}/cheapestPerDay` |

## 🔗 Parametri dell'indirizzo

Esempio: [da Torino ovunque, circa 3 giorni, massimo 60 €](https://tongatron.org/ryanair-search/?from=TRN&dest=all&months=3&stay=3&tol=1&max=60&sort=price)

| Parametro | Significato | Valori |
|---|---|---|
| `scope` | elenco delle partenze | `it`, `all` |
| `from` | aeroporto di partenza | codice IATA |
| `dest` | destinazione | codice IATA o `all` |
| `months` | mesi da analizzare | 1–12 |
| `stay` | durata in giorni | 1–30 |
| `tol` | tolleranza in giorni | 0–7 |
| `max` | spesa massima A/R in euro | 1–2000 |
| `sort` | ordinamento | `date`, `price` |
| `view` | vista | `list`, `cards` |
| `lang` | lingua (facoltativa: se manca decide il Paese del visitatore) | `it`, `en` |

## 🚀 Avvio in locale

Niente da installare né da compilare:

```bash
git clone https://github.com/tongatron/ryanair-search.git
```

```bash
cd ryanair-search && python3 -m http.server 8080
```

Poi apri <http://localhost:8080>. Aprire `index.html` come file non basta: il service worker richiede `localhost` o HTTPS.

## 🗂️ Struttura

```
index.html            interfaccia
app.js                filtri, chiamate a Ryanair, combinazione dei voli, traduzioni
styles.css            tema
service-worker.js     cache offline dei file dell'app
manifest.webmanifest  installazione come app
vendor/               Bootstrap e Bootstrap Icons
```

Dopo una modifica a `app.js` o `styles.css`, aggiorna il numero `?v=` in `index.html` e `service-worker.js`, insieme a `CACHE_VERSION`: altrimenti chi ha già aperto l'app continua a vedere la versione vecchia.

## ⚠️ Da sapere

- Progetto personale, **non affiliato a Ryanair**.
- Gli endpoint non sono documentati ufficialmente e possono cambiare senza preavviso.
- I prezzi sono quelli al momento della ricerca, per un adulto: controlla sempre il totale su Ryanair prima di comprare.
- Offline si apre l'interfaccia, ma per cercare serve la connessione.

---

<div align="center">

Fatto a Torino da [Tongatron](https://tongatron.org/)

</div>
