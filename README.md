<p align="center">
  <img src="assets/icon-512.png" alt="VC6 Discovery" width="120">
</p>

<h1 align="center">VC6 Discovery</h1>

<p align="center">
  <b>🇮🇹 La mappa interattiva dei segreti di GTA VI</b> · <b>🇬🇧 The interactive map of GTA VI secrets</b><br>
  <a href="https://carellice.github.io/vc6discovery/">carellice.github.io/vc6discovery</a>
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="VC6 Discovery home" width="100%">
</p>

**[Italiano](#-italiano)** · **[English](#-english)**

---

## 🇮🇹 Italiano

### Cos'è

VC6 Discovery è un fan site su **Grand Theft Auto VI**. Mostra sulla **mappa ufficiale di Leonida** i punti che vale la pena raggiungere:

| Categoria | Cosa trovi |
|---|---|
| 🚗 **Veicoli** | Supercar nascoste, elicotteri, aerei, jet militari, moto e barche rare |
| 💰 **Soldi** | Stash, casseforti, cacce al tesoro, ricettatori e lavori che pagano |
| ⚡ **Glitch** | Duplicazioni, loop di bottino, trucchi fuori mappa, con lo stato dopo l'ultima patch |
| 👁 **Segreti** | Easter egg, missioni nascoste, misteri e tributi a film e serie |

Ogni punto ha una scheda con **perché vale il viaggio**, **come si fa passo per passo**, il **premio**, gli **avvisi** e le **fonti**.

### Funzioni

- Mappa del gioco dettagliata fino alle singole strade ed edifici (tasselli di [GTAVIMap](https://jeanropke.github.io/GTAVIMap/), con MapLibre)
- Mappa su una pagina a parte a tutto schermo (`map.html`): zoom con rotella, pinch o tasti +/−
- Le schede categoria della home aprono la mappa già filtrata (es. `map.html?c=secret`)
- Clic su un punto: la mappa vola lì, lo evidenzia e sbiadisce gli altri
- Filtri per categoria, ricerca, settore della griglia (es. **G8**) per ogni punto
- Stato dei glitch: **Funziona**, **Incerto**, **Patchato**
- **Italiano e inglese**: lingua scelta in automatico dal browser, cambiabile in alto a destra
- Funziona su desktop e mobile

<p align="center"><img src="docs/map.jpg" alt="Mappa con un punto selezionato" width="100%"></p>

### Provarlo in locale

Non serve installare nulla (serve internet per la mappa). Apri `index.html` nel browser, oppure avvia un server statico:

```bash
python -m http.server 8000
# poi apri http://localhost:8000
```

### Struttura

```
index.html        home: presentazione, categorie, regole
map.html          mappa a tutto schermo (MapLibre), lista, filtri e schede
data.js           dati dei punti (in italiano), icone, coordinate, cambio lingua
style.css         stile di entrambe le pagine
i18n.js           testi dell'interfaccia (it/en) e traduzione inglese dei punti
favicon.ico
assets/
  hero.jpg, cat-*.jpg immagini generate con ChatGPT
  icon-512.png, apple-touch-icon.png, favicon-32.png, logo-64.png
docs/             screenshot per questo README
```

### Aggiungere un punto

1. In `data.js`, aggiungi un oggetto all'array `POI`: categoria (`c`), nome (`n`), posizione: `g:[x,y]` in coordinate di gioco (le trovi nei dati di GTAVIMap) oppure `x`,`y` in pixel del poster ufficiale 2805×3840, zona (`z`), `why`, passi (`how`), premio (`r`), avviso (`w`, facoltativo), fonti (`s`). Per i glitch aggiungi `st`: `ok`, `maybe` o `no`.
2. In `i18n.js`, aggiungi la traduzione inglese in `POI_EN` **nella stessa posizione**. Se gli array non sono allineati, la console lo segnala.

### Avvertenze

- **Fan site non ufficiale**, non affiliato a Rockstar Games o Take-Two.
- Immagini della mappa © Rockstar Games. Tasselli e coordinate di gioco da [GTAVIMap](https://jeanropke.github.io/GTAVIMap/) di jeanropke, caricati dal suo CDN.
- 83 punti su 95 usano le coordinate esatte del gioco; gli altri sono convertiti dal poster ufficiale (errore medio ~130 m) e controllati a vista.
- I dati vengono da guide e video della community (fine novembre / inizio dicembre 2026), compresi post di r/GTA6 riportati dalle guide, e **non sono verificati in gioco**. I glitch possono essere chiusi da una patch in qualsiasi momento.
- Alcuni glitch dei vestiti sono segnati come contenuto per adulti (18+).

---

## 🇬🇧 English

### What it is

VC6 Discovery is a fan site about **Grand Theft Auto VI**. It shows the spots worth reaching on the **official map of Leonida**:

| Category | What you'll find |
|---|---|
| 🚗 **Vehicles** | Hidden supercars, helicopters, planes, military jets, rare bikes and boats |
| 💰 **Money** | Stashes, safes, treasure hunts, fences and jobs that pay |
| ⚡ **Glitches** | Duplications, loot loops, out-of-bounds tricks, with their status after the latest patch |
| 👁 **Secrets** | Easter eggs, hidden missions, mysteries and tributes to films and TV |

Every spot has a card with **why it's worth the trip**, **step-by-step how-to**, the **reward**, **warnings** and **sources**.

### Features

- In-game map detailed down to single streets and buildings (tiles from [GTAVIMap](https://jeanropke.github.io/GTAVIMap/), with MapLibre)
- Map on its own full-screen page (`map.html`): zoom with the scroll wheel, a pinch or the +/− buttons
- The category cards on the home page open the map already filtered (e.g. `map.html?c=secret`)
- Click a spot: the map flies there, highlights it and fades the others
- Category filters, search, grid sector (e.g. **G8**) for every spot
- Glitch status: **Works**, **Unclear**, **Patched**
- **Italian and English**: picked automatically from the browser language, switchable at the top right
- Works on desktop and mobile

<p align="center"><img src="docs/categories.jpg" alt="Categories" width="100%"></p>

### Run it locally

Nothing to install (the map needs an internet connection). Open `index.html` in a browser, or start a static server:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

### Structure

```
index.html        home: intro, categories, rules
map.html          full-screen map (MapLibre), list, filters and cards
data.js           spot data (in Italian), icons, coordinates, language switch
style.css         styles for both pages
i18n.js           UI strings (it/en) and English translation of the spots
favicon.ico
assets/
  hero.jpg, cat-*.jpg images generated with ChatGPT
  icon-512.png, apple-touch-icon.png, favicon-32.png, logo-64.png
docs/             screenshots for this README
```

### Adding a spot

1. In `data.js`, add an object to the `POI` array: category (`c`), name (`n`), position: `g:[x,y]` in game coordinates (as in the GTAVIMap data) or `x`,`y` in pixels of the 2805×3840 official poster, area (`z`), `why`, steps (`how`), reward (`r`), warning (`w`, optional), sources (`s`). For glitches add `st`: `ok`, `maybe` or `no`.
2. In `i18n.js`, add the English translation to `POI_EN` **at the same position**. If the arrays drift apart, the console tells you.

### Disclaimer

- **Unofficial fan site**, not affiliated with Rockstar Games or Take-Two.
- Map imagery © Rockstar Games. Tiles and game coordinates from [GTAVIMap](https://jeanropke.github.io/GTAVIMap/) by jeanropke, loaded from its CDN.
- 83 of 95 spots use exact in-game coordinates; the others are converted from the official poster (~130 m average error) and checked by eye.
- Data comes from community guides and videos (late November / early December 2026), including r/GTA6 posts quoted by the guides, and is **not verified in-game**. Glitches can be patched at any time.
- Some clothing glitches are marked as adult content (18+).
