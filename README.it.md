[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Comparatore

![Comparatore: incolla due testi, vedi il diff](docs/screenshot-comparatore-it.png)

![Demo Comparatore: incolla, confronta, salva — passo passo](docs/demo-comparatore-it.gif)

Web app, il tuo **comparatore locale di testi**: incolla testo A e testo B, diff parola per parola con similarità %, aggiunte/tolte evidenziate, storico con media, grafico per confronto ed export TXT. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🔍 Diff LCS a parole (prime 500 per testo), similarità %, conteggi uguali/aggiunte/tolte
- 🟩🟥 Aggiunte verdi, tolte rosse barrate, vista inline leggibile
- 📊 Storico con similarità media + grafico a barre, ricerca per titolo, export CSV
- 📤 Export diff TXT, zero dipendenze, installabile, 100% offline, 🌐 5 lingue UI

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Comparatore.git
cd BoduareLabs-NEW-Comparatore
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Nuovo: incolla testo A e testo B, premi Confronta, controlla, Salva.
3. Il Risultato mostra il diff evidenziato; lo storico segue la similarità.

## Privacy

Tutto resta sul tuo dispositivo (localStorage).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
