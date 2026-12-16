# b33goldhen

Host **statico** per PS4 firmware **14.04**: avvia GoldHEN dal browser della
console con un solo tasto, senza PC e senza server locale.

Questa è la versione GitHub Pages di `1404hen-main`: la sequenza a 7 step che
prima veniva pilotata da `serve_1404.py` tramite `/cmd` e `/result` ora gira
interamente nella pagina, dentro lo stesso scope della primitiva exploit.

## Come si usa

1. Apri sul browser della PS4:
   `https://<utente>.github.io/b33goldhen/`
2. Aspetta che il pulsante grande passi da **WAIT** a **JB**.
3. Premi **JB** una sola volta.
4. Lascia lavorare i 7 step. Quando lo step 7 passa, HEN parte e SceShellUI si
   riavvia: lo schermo lampeggia e la pagina si chiude. È il risultato atteso.

Regole importanti:

- **Una pressione per boot.** Un secondo tentativo nello stesso avvio non è
  supportato: fai un cold boot della PS4.
- **Non ricaricare e non tornare indietro** mentre la sequenza è in corso.
- La PS4 deve avere accesso a internet per scaricare pagina, script e blob da
  GitHub Pages.
- Funziona solo su PS4 con firmware **14.04**. Non è per PS5 e non è per altri
  firmware PS4.

## Cosa fa il pulsante JB

Gli step, l'ordine e i gate sono gli stessi di `JB_STAGES` in
`serve_1404.py` / `README-1404.md`:

| # | step | sorgente / comando | gate nella risposta della console |
|---|------|--------------------|-----------------------------------|
| 1 | kernel chain + `.text` patches | `stages/01_fire_bh.js` | `"JLE":true` e `"bad":0,"sy_call":true` |
| 2 | safe-exit gate | `JSON.stringify({safe:…, verdict:…})` | `"verdict":"SAFE-TO-DIE"` |
| 3 | HEN loader | `stages/02_hen_def.js` | `H4 ready` |
| 4 | payload allowlist | `H4.load()` | `"passed":true` |
| 5 | map RWX + copy | `H4.mapit()` | `"spotBad":0` |
| 6 | byte read-back | `H4.check()` | `"ready":true` |
| 7 | launch | `H4.go('LAUNCH')` | `"started":true` |

Se un gate non è presente nella risposta, il runner si ferma e mostra il
dettaglio nello stato; gli step successivi non vengono eseguiti.

## Differenze rispetto a `1404hen-main`

- `index.html`: nuova interfaccia, con pulsante JB, barra di avanzamento,
  checklist dei 7 step, stato del motore e log live. UI in ES5 e CSS compatibile
  con WebKit vecchi; nessuna dipendenza esterna.
- `chain_afunix.js`:
  - aggiunto il runner statico locale (`window.__b33Run`) subito prima del
    vecchio ramo REPL; usa `fetch` per i due stage, `eval` nello stesso scope
    della primitiva e gli stessi gate del server;
  - `post()` non invia più log a `/t` (non esiste su GitHub Pages);
  - il bootstrap e la primitiva non sono stati riscritti.
- `stages/01_fire_bh.js`: la funzione `CK()` incrementa ancora il contatore ma
  non fa più la XHR sincrona verso `/t`.
- `stages/02_hen_def.js`: la XHR di log verso `/t` è stata rimossa e
  `URL4` è ora relativo (`patches/hen_1404_v2.bin`) per funzionare sotto il
  sottopath `/b33goldhen/` di GitHub Pages.
- Aggiunti `assets/site.css`, `assets/favicon.svg`, `404.html`, `.nojekyll`.
- `h.html` è un alias della stessa pagina di `index.html`.

I file binari (`patches/hen_1404_v2.bin`, `hen.bin`, `kpayload.bin`,
`payload.bin`, `patches/1404patch.bin`) e i moduli non modificati
(`core.js`, `mem.js`, `int64.js`, `ps4_offsets.js`, `rpc_worker.js`) sono copie
byte-per-byte dell'originale. `.gitattributes` disattiva la conversione dei
line ending.

## Struttura

```text
b33goldhen/
├── index.html                 # host one-button (nuova UI)
├── h.html                     # alias di index.html
├── 404.html
├── assets/
│   ├── site.css
│   └── favicon.svg
├── chain_afunix.js            # bootstrap + runner statico locale
├── core.js
├── mem.js
├── int64.js
├── ps4_offsets.js
├── rpc_worker.js
├── stages/
│   ├── 01_fire_bh.js
│   └── 02_hen_def.js
├── patches/
│   ├── hen_1404_v2.bin
│   └── 1404patch.bin
├── payload.bin
├── hen.bin
├── kpayload.bin
├── .gitattributes
├── .nojekyll
└── README.md
```

## Pubblicare su GitHub Pages

Il repository deve chiamarsi **`b33goldhen`**.

```bash
cd b33goldhen
git init
git add .
git commit -m "b33goldhen: PS4 14.04 static GoldHEN host"
git branch -M main
git remote add origin https://github.com/<TUO_UTENTE>/b33goldhen.git
git push -u origin main
```

Poi su GitHub: **Settings → Pages → Build and deployment → Deploy from a
branch → main / (root) → Save**. Dopo la pubblicazione il sito sarà su:

```text
https://<TUO_UTENTE>.github.io/b33goldhen/
```

Non serve alcun workflow o server: sono tutti file statici. `.nojekyll` evita
l'elaborazione Jekyll.

### Cache e aggiornamenti

GitHub Pages/CDN può cachare i file per alcuni minuti. Le URL degli asset
principali hanno già un parametro di versione (`?v=b33-1`); se modifichi
`index.html`, `chain_afunix.js`, gli stage o `core.js`, incrementa la versione
corrispondente (es. `b33-2`) per forzare il download sulla PS4.

## Test e stato

- La pagina è stata provata in un browser desktop: layout, caricamento del
  modulo, messaggio di firmware non supportato e stati della UI.
- La logica del runner statico replica 1:1 i 7 comandi e i gate del runner
  Python già usato con successo su hardware il 05/12/2026.
- **Il primo avvio reale da GitHub Pages su una PS4 14.04 non è ancora stato
  eseguito.** Il runner Python originale, inoltre, era stato provato contro una
  console finta (happy path e gate forzato), non ancora con un test reale del
  pulsante. Il primo test su PS4 va fatto con un cold boot.

## Avvertenze

- Ricerca e homebrew sulla propria console, a proprio rischio. I patch al
  kernel possono mandare la console in panic.
- La sequenza lascia blocchi DMEM e un po' di VA allocati fino al reboot;
  è normale in una sessione HEN.
- Nulla su `/data/hen`, `hen.ini`, plugin o impostazioni viene cancellato.
- Nessuna affiliazione con Sony.

## Crediti

- **saudiD0s** — exploit 14.04
- **Dids** — porta GoldHEN 14.04
- **Mansour** — [x.com/iiMansourrr](https://x.com/iiMansourrr)
- **SiSTRo** — [ko-fi.com/sistro/shop](https://ko-fi.com/sistro/shop)
- **GoldHEN** — [github.com/GoldHEN](https://github.com/GoldHEN/)
- **Scene-Collective/ps4-hen** — [github.com/Scene-Collective/ps4-hen](https://github.com/Scene-Collective/ps4-hen/tree/main)

Grazie a tutti quelli che hanno contribuito e supportato il progetto.
