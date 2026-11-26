# Palestra Musicale 🎵

Applicazione leggera e gratuita per esercitarsi con scale maggiori, scale minori, intervalli ed ear training su smartphone e computer.

## Livelli delle scale
- **Base:** 7 toniche naturali.
- **Intermedia:** 11 toniche, comprese Si♭, Mi♭, Fa♯, Do♯.
- **Avanzata:** tutte le 15 tonalità maggiori tradizionali.
- **Esperto:** 6 tonalità maggiori teoriche che possono richiedere doppi accidenti.
- **Personalizzato:** scegli liberamente una o più delle 21 toniche disponibili; le selezioni rimangono memorizzate nel browser.

Le scale sono estratte in modo casuale, senza ripetizioni fino alla fine del giro delle toniche selezionate. I tasti delle note sono sempre mescolati.

## Altre caratteristiche
- Modalità per riconoscere gli intervalli; in Personalizzato le note iniziali sono tratte dalle toniche scelte.
- Nomi delle note italiani (Do Re Mi) o inglesi (C D E).
- Inserimento delle note esclusivamente con pulsanti.
- Supporto ai doppi diesis (♯♯) e doppi bemolli (♭♭) nei livelli Esperto e Personalizzato.
- Correzione ortografica e enarmonica, suggerimenti e statistiche salvate localmente nel browser.
- Nessun backend; le impostazioni dell'utente non sono caricate su un server.

## Il sito
https://superrickypedia.github.io/palestra-musicale/

## File
- `index.html` — interfaccia e logica
- `manifest.webmanifest` — dati della web app
- `sw.js` — supporto alla cache offline quando pubblicato su HTTPS
- `icon.svg` — icona

## Scale minori

La nuova modalità **Minori · percorso completo (3)** guida un blocco di esercizi su un'unica tonica:

1. Completare la minore **naturale**.
2. Rispondere al quiz sulla **relativa maggiore** (stessa armatura, terza minore sopra la tonica minore).
3. Passare alla **armonica**, alzando la settima rispetto alla naturale, e poi riconoscere la relativa maggiore.
4. Passare alla **melodica classica**: alzare sesta e settima in salita, usare la naturale in discesa e infine rispondere al quiz sulla relativa maggiore.

Nella minore naturale, rispetto alla **maggiore parallela** (stessa tonica), terza, sesta e settima sono abbassate di un semitono. La relativa maggiore non va confusa con la parallela.

Le tre forme possono anche essere esercitate separatamente. La selezione delle toniche e le alterazioni doppie restano supportate. Gli esercizi sono completamente interattivi e senza tastiera virtuale.

## Ear Training
- **Audio campionato**: suoni registrati di pianoforte, chitarra acustica, violino e flauto. I campioni vengono caricati su richiesta dal servizio jsDelivr (origine del progetto `nbrosowsky/tonejs-instruments`) e memorizzati nella cache del browser. Per gli intervalli la frequenza è adattata usando il normale playback rate Web Audio.
- **Audio sintetico alternativo**: disponibile nel menu dell'Ear Training; viene usato automaticamente se i campioni registrati non sono raggiungibili, anche offline.
- Intervalli melodici ascoltabili e riascoltabili con numero e qualità da riconoscere; sono accettate tutte le risposte enarmoniche con la stessa distanza in semitoni.
- Timbri sintetizzati in locale: pianoforte, chitarra, violino e flauto; modalità casuale o ensemble.
- Volume interno regolabile. Nessun file audio esterno e nessun server necessario.

Tutte le funzionalità sono disponibili all'indirizzo pubblico del sito sopra indicato.


## Licenza e provenienza dei campioni
Le registrazioni sono tratte da [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments), raccolta di **Nicholaus P. Brosowsky**, e sono distribuite secondo **Creative Commons Attribution 3.0 (CC BY 3.0)**: https://creativecommons.org/licenses/by/3.0/.

Fonte originale dei campioni: [sample-source-info.txt](https://github.com/nbrosowsky/tonejs-instruments/blob/master/sample-source-info.txt).
- Pianoforte, violino e flauto: **Versilian Studios Chamber Orchestra 2 (VSO2)**.
- Chitarra acustica: **University of Iowa Musical Instrument Samples**.

I campioni vengono scelti, trasposti e riprodotti nel browser; non sono inclusi come file binari nel repository. La loro fornitura tramite CDN richiede una connessione iniziale e può comunicare al gestore CDN l'indirizzo IP dell'utente. La modalità con sintesi locale non richiede campioni esterni.
