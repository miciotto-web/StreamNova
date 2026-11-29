# StreamNova — Distribuzione

Repository **ufficiale di distribuzione** di StreamNova. Contiene **solo** le release
pubblicate e i binari (APK) scaricabili: il codice sorgente non risiede qui.

- **Codice sorgente**: privato, in un repository separato e accessibile solo a chi ha
  l'autorizzazione.
- **Release e APK**: pubbliche in questo repository — è il canale usato dall'aggiornamento
  in-app dell'applicazione.

## Aggiornamento in-app

L'app verifica la presenza di una nuova release via API GitHub e scarica l'APK compatibile
con l'architettura del dispositivo:

- controllo: `GET https://api.github.com/repos/miciotto-web/StreamNova/releases/latest`
- asset: `StreamNova-<abi>-release.apk` (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) e
  `StreamNova-universal-release.apk` come fallback universale
- integrità: ogni asset pubblica un digest SHA-256, verificato dall'app prima dell'installazione

Il download parte solo su richiesta esplicita dell'utente.

## Documentazione

- Sito documentale: <https://miciotto-web.github.io/StreamNova/>
- Privacy Policy e Termini di servizio: <https://miciotto-web.github.io/StreamNova/>

## Segnalazione problemi

Le issue di questo repository sono il canale pubblico per segnalazioni e richieste.
