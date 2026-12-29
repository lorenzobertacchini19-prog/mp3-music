# MP3 Music — prototipo PWA

## Avvio e installazione su iPhone
1. Pubblica i file di questa cartella su un hosting HTTPS statico (ad esempio GitHub Pages).
2. Apri l'indirizzo pubblicato con Safari su iPhone.
3. Tocca Condividi → Aggiungi alla schermata Home → Aggiungi.

## Come funziona
- La ricerca usa l'API pubblica di Internet Archive.
- Per ogni risultato controlla i metadati e mostra soltanto elementi con URL di licenza Creative Commons selezionati o pubblico dominio e file MP3.
- Il pulsante apre il file MP3 originale. In Safari scegli Download; il file si trova in File → Download.

## Limiti del prototipo
- È una prima versione dimostrativa: i metadati e le licenze sono forniti dagli uploader e vanno verificati nella pagina originale prima di riutilizzare il brano.
- Non tutti i risultati audio dell'archivio sono MP3 o hanno una licenza esplicita, quindi possono non comparire.
- Non scarica musica da YouTube e non aggira DRM o restrizioni.
- Il salvataggio dei download è gestito da Safari/iOS, non dall'app web.
- Per una versione pubblica e robusta serviranno ulteriori controlli di licenza, gestione degli errori e test su iPhone.

## File
- `index.html`: interfaccia e ricerca
- `manifest.webmanifest`: configurazione installazione
- `sw.js`: cache essenziale offline
- `icon.svg`: icona
