# kai-faceid

Pagina della Mini App di Telegram con cui il bot personale K.A.I. chiede la conferma con **Face ID** per le azioni critiche.

- **Non contiene segreti.** La pagina chiede Face ID tramite il `BiometricManager` ufficiale di Telegram e calcola una firma HMAC-SHA256 di un codice monouso con un segreto custodito nel Portachiavi dell'iPhone.
- I dati vanno **solo al bot**, tramite Telegram (`sendData`).
- È pubblicata con GitHub Pages solo perché Telegram apre le Mini App da indirizzi HTTPS.

Documentazione: https://core.telegram.org/bots/webapps
