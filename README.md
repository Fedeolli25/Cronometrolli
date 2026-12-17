# Tempo alzata → attacco

Web app per cronometrare, da clip video, il tempo tra il tocco della palleggiatrice e il tocco d'attacco.

- Carica una o più clip (restano sul computer, nulla viene caricato online).
- L'app segue il pallone e propone i due tocchi; si controlla e si corregge fotogramma per fotogramma.
- Misure salvate nel browser, statistiche per tipo di alzata, esportazione CSV.
- Esportazione delle clip in MP4 con un cronometro sul video: parte sul tocco della palleggiatrice e si ferma sul colpo d'attacco.

Consigliato: Chrome o Edge (decodifica esatta di ogni fotogramma con WebCodecs).

## File
- `index.html` — l'app
- `mp4box.all.min.js` — libreria per leggere i file MP4 ([mp4box.js](https://github.com/gpac/mp4box.js), licenza BSD-3, vedi `mp4box-LICENSE`)
- `mp4-muxer.js` — libreria per creare i file MP4 esportati ([mp4-muxer](https://github.com/Vanilagy/mp4-muxer), licenza MIT, vedi `mp4-muxer-LICENSE`)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — installazione come app e uso offline
