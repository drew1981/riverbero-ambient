# Riverbero Ambient — code lunghe e calde per la musica dei tuoi video

Un'app di riverbero pensata per la musica ambient: carichi un video o un audio, scolpisci lo spazio, ascolti il risultato in tempo reale ed esporti l'audio in WAV oppure direttamente il video con il riverbero applicato. Funziona nel browser, su computer e telefono, senza installare niente; tutto resta sul tuo dispositivo.

- **Code lunghissime:** dalla stanza di legno alla cattedrale e alla "nebbia infinita", con riverbero a convoluzione calcolato sul momento.
- **Più di 30 controlli** divisi per sezione: spazio, calore della coda, tono, movimento, shimmer, ducking, mix.
- **Ascolto in tempo reale** mentre muovi i cursori, con confronto tra originale e riverbero e modalità loop.
- **Preset pronti** e preset personali salvati sul dispositivo, più il tasto **Sorpresa** per un riverbero casuale.
- **Esporta audio WAV** (più veloce del tempo reale) ed **esporta il video** con il riverbero già mixato.
- **Suono demo** incluso (arpeggio in Fa) per provare subito.

| File | Cosa contiene |
|---|---|
| `index.html` | l'app completa in un solo file (HTML, CSS e JavaScript) |

---

## 1. Installazione

Non serve installare nulla.

- **Dal computer:** scarica `index.html` e aprilo con Chrome, Edge o Firefox.
- **Online con GitHub Pages:** in questo repository vai su **Settings → Pages**, scegli **Deploy from a branch**, branch `main` e cartella `/ (root)`, poi **Save**. Dopo un minuto l'app è su `https://drew1981.github.io/riverbero-ambient/`.
- **Sul telefono come app:** apri il link di GitHub Pages con Chrome e scegli **⋮ → Aggiungi a schermata Home**.

Per l'export video serve un browser recente (Chrome o Edge): usa le API di registrazione del browser.

## 2. Uso

1. **Carica video o audio**, oppure premi **Usa il suono demo**.
2. Scegli un **preset** come punto di partenza.
3. Regola i cursori ascoltando. Con **Originale** confronti il suono senza riverbero, con **Loop** ripeti il brano.
4. **Esporta audio WAV** per avere solo l'audio, oppure **Esporta video con riverbero** per il video pronto da pubblicare.
5. **Condividi l'ultimo file** lo manda direttamente a un'altra app.

Il video si registra in tempo reale: tieni lo schermo acceso e resta sulla pagina finché l'export finisce.

Doppio tocco sul nome di un cursore per riportarlo al valore iniziale. I cursori di **Spazio** e **Calore** ricalcolano la coda (serve un istante); tutti gli altri cambiano il suono subito.

## 3. Preset

Cattedrale calda · Nebbia infinita · Oceano lento · Shimmer celeste · Piastra morbida · Fioritura dolce · Stanza di legno · Respiro al contrario · Melodia in primo piano

Con **Salva il mio** salvi le impostazioni correnti con un nome.

## 4. Controlli

| Sezione | A cosa serve | Controlli |
|---|---|---|
| Spazio | durata e forma della coda (ricalcola lo spazio) | Decadimento (RT60), Pre-delay, Fioritura, Dimensione, Diffusione, Prime riflessioni, Coda al contrario |
| Calore della coda | quanto restano vivi bassi e acuti mentre la coda si spegne | Durata degli acuti, Frequenza smorzamento, Durata dei bassi, Frequenza dei bassi |
| Tono del riverbero | filtri e saturazione sul solo segnale riverberato | Taglio bassi, Taglio acuti, Calore (250 Hz), Aria (8 kHz), Saturazione nastro |
| Movimento e ampiezza | modulazione lenta e larghezza stereo | Profondità modulazione, Velocità modulazione, Ampiezza stereo |
| Shimmer | coda che sale di intervallo, effetto "celeste" | Quantità shimmer, Intervallo, Cascata, Tono shimmer |
| Ducking | il riverbero si abbassa quando la musica suona e sboccia nelle pause | Quantità ducking, Sensibilità, Morbidezza |
| Mix e uscita | bilanciamento tra originale e riverbero | Suono originale, Riverbero, Volume uscita, Limiter anti-distorsione |
| Export | opzioni del file esportato | Formato WAV, Normalizza a −1 dB, Includi la coda finale, Dissolvenza finale |

## 5. Note tecniche

- Tutto in un file, senza server: l'elaborazione avviene nel browser con la Web Audio API.
- La coda del riverbero è una risposta all'impulso generata in base ai parametri di Spazio e Calore e applicata per convoluzione.
- L'export audio usa un rendering offline, più veloce del tempo reale.
- L'export video registra il video con l'audio elaborato; la durata nel file viene corretta, così i social non tagliano il video ai primi secondi.
- Font: Bricolage Grotesque e IBM Plex da Google Fonts; muxer MP4 [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) caricato da CDN.
- La stessa pagina contiene il collegamento per la versione Android: nell'app nativa l'audio finisce in `Music/Riverbero` e il video in `Movies/Riverbero`.

---

Un progetto di **wired.velvet** · [Instagram](https://www.instagram.com/wired.velvet/)
