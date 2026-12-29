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


## Nuova funzione: conversione locale in MP3
La sezione "Converti un tuo video in MP3" consente di scegliere un file video/audio locale (ad esempio MP4 o MOV) e convertirlo in MP3 a 320 kbps nel browser tramite FFmpeg.wasm. Il file selezionato non viene caricato sul server dell'app; il motore FFmpeg viene scaricato dal CDN al primo utilizzo. Su iPhone/iPad la conversione di file molto grandi può fallire per limiti di memoria: provare con file più brevi o leggeri. Il pulsante finale scarica il risultato, che Safari può salvare nell'app File.

Questa funzione converte file locali che l'utente possiede o è autorizzato a convertire. Non estrae l'audio da URL YouTube e non aggira DRM o restrizioni della piattaforma.


## Versione 3: importazione da link diretto
È stato aggiunto un campo per importare link HTTP/HTTPS diretti a file audio/video autorizzati. Il browser scarica il file con fetch e lo converte localmente a MP3 320 kbps tramite FFmpeg.wasm. Il server remoto deve consentire CORS e non deve richiedere autenticazione. Le pagine e i link normali di YouTube non sono supportati: questa funzione non estrae contenuti da YouTube né aggira le sue restrizioni.
