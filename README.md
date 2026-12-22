# Istruzioni per buildare il sito de The Kollege

Prequisiti:
- [npm](https://nodejs.org/en/download)

Bisogna installare tutte le dipendenze del sito, facendo `npm i` in riga di comando. Dopo di che, bisogna andare in astro.config.mjs e cancellare le penultime due righe, per essere chiari, è c'è scritto `site` e `base`. Infine, si fa `npm run build` e i files del sito si trovano in `/dist`.
