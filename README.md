# Github Repo Music Player 🎧

![Github Repo Music Player](assets/og-cover.jpg)

**La musica delle tue repository GitHub, da ascoltare online.**

▶ **Provalo ora: https://sciascillo.github.io/github-repo-music-player/**

Github Repo Music Player è un piccolo sito-tool statico (un solo file `index.html`, nessuna dipendenza)
che legge le repository di un utente GitHub, le scandisce alla ricerca di file audio
(mp3, m4a, aac, ogg, opus, wav, flac) e li riproduce in streaming direttamente da GitHub,
senza scaricarli su un server.

## Come funziona

1. Inserisci un nome utente GitHub (predefinito: `sciascillo`).
2. Github Repo Music Player carica le sue repository tramite l'API pubblica di GitHub e scandisce
   l'albero dei file di ciascuna (branch predefinito), con cache locale nel browser.
3. Scegli **Tutte le repository** per una libreria unica, oppure una singola repo dal
   menu a tendina. Puoi anche scrivere `utente/repository` e premere Invio per aprire
   qualsiasi repo pubblica.
4. Clicca un brano e ascoltalo: player con anello di avanzamento (cliccabile per
   saltare a un punto), waveform, shuffle, repeat, volume, ricerca, copertina
   automatica (immagine nella cartella del brano o avatar), Media Session
   (controlli di sistema / cuffie) e link condivisibili con `?user=&repo=&track=`.

## Repository private e limiti API

Senza token vengono lette solo le repo **pubbliche** e GitHub concede 60 richieste/ora
per IP. Nella pagina puoi aggiungere un *fine-grained personal access token* con
permesso di sola lettura sui contenuti: vedrai anche le tue repo private e il limite
sale a 5.000 richieste/ora. Il token resta solo nel `localStorage` del tuo browser e
viene inviato esclusivamente a `api.github.com`.

Nota: i file gestiti con **Git LFS** non sono riproducibili via raw URL (GitHub
restituisce il file puntatore); Github Repo Music Player li segnala nella lista.

## Pubblicazione su GitHub Pages

1. Crea una repository pubblica (es. `github-repo-music-player`) e carica `index.html` (e questo README).
2. In **Settings → Pages** scegli *Deploy from a branch*, branch `main`, cartella `/ (root)`.
3. Dopo un minuto il sito è online su `https://<utente>.github.io/github-repo-music-player/`.

In alternativa, rinominando la repo in `<utente>.github.io` il sito diventa la home
personale su `https://<utente>.github.io/`.

## Sviluppo locale

Basta aprire `index.html` nel browser, oppure servire la cartella:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

I brani riprodotti restano di proprietà dei rispettivi autori.
