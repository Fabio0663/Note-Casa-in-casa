# Note di casa in casa: come metterla online

Questa cartella contiene l'app completa. Per farla usare a chiunque, senza account, basta caricare **tutti i file così come sono** su un sito gratuito. Il metodo consigliato è GitHub Pages.

File presenti: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png` (questo `LEGGIMI.md` si può caricare o no, è indifferente).

---

## Metodo A: GitHub Pages dal browser (circa 10 minuti, meglio da computer)

1. Vai su https://github.com e crea un account gratuito (se non ce l'hai).
2. In alto a destra: **+** → **New repository**.
   - Nome: per esempio `note-casa`
   - Visibilità: **Public** (con l'account gratuito GitHub Pages funziona solo con repository pubblici; è pubblico solo il codice dell'app, **non i dati**, che restano sui telefoni)
   - Clic su **Create repository**.
3. Nella pagina del repository: **Add file** → **Upload files**. Trascina dentro tutti i file della cartella (non la cartella stessa) e clic su **Commit changes**.
4. Vai su **Settings** → **Pages** (menu a sinistra).
   - In *Build and deployment* → *Source*: **Deploy from a branch**
   - Branch: **main**, cartella **/ (root)** → **Save**.
5. Aspetta 1–2 minuti e ricarica la pagina Settings → Pages: compare l'indirizzo, del tipo
   `https://TUONOME.github.io/note-casa/`

Quell'indirizzo è il link da dare a chi deve usare l'app.

## Metodo B: farlo fare a Claude Code

Sul computer, con Claude Code installato e un account GitHub, apri il terminale nella cartella con questi file e scrivi:

> Pubblica questa cartella su GitHub Pages in un nuovo repository pubblico chiamato note-casa e dammi l'indirizzo finale.

---

## Installare l'app sull'iPhone (per ogni persona)

1. Apri il link in **Safari** (non in altre app), **con la rete attiva**.
2. Tocca **Condividi** (o **…** → **Condividi** su iOS recenti), scorri e scegli **Aggiungi alla schermata Home**.
3. Apri l'app **dall'icona** almeno una volta con la rete: da quel momento si apre anche senza segnale.

Usare sempre l'icona, non Safari: i dati salvati dall'icona e quelli salvati in Safari sono separati.

## Cose importanti da sapere

- **I dati stanno solo sul telefono.** Nessun server, nessun account, nessuno li vede. Ma se il telefono si perde o l'icona viene eliminata, i dati si perdono.
- **Backup:** pulsante **Backup** in alto → *Crea backup e salvalo* → salvalo in File/iCloud o invialo a te stesso. Il pulsante diventa **arancione** se sono passati 7 giorni dall'ultimo backup.
- **Passare i dati su un altro telefono:** backup sul primo, poi *Ripristina da un file di backup* sul secondo. Il ripristino aggiunge, non cancella.
- **PDF degli assenti:** si crea anche offline e si apre il menu di condivisione di iOS (WhatsApp, Mail, AirDrop…).
- **Privacy:** indirizzo + civico + campanello identificano una famiglia: sono dati personali anche senza nome. Evitare nomi e informazioni sensibili nelle note.

## Pubblicare una versione aggiornata

1. Sostituisci i file su GitHub (Add file → Upload files, stessi nomi).
2. In `sw.js` cambia `note-casa-v1` in `note-casa-v2` (poi v3, ecc.): senza questo passaggio i telefoni possono continuare a usare la versione vecchia.
3. Sui telefoni l'aggiornamento arriva alla seconda apertura con rete. I dati non si perdono.
