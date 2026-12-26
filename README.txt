MY CHESS — guida rapida

1) Apri index.html con un browser moderno. Per le regole e la legalità delle mosse serve una connessione internet perché chess.js viene caricato da CDN.
2) Il sito è statico: HTML, CSS e JavaScript. Le partite e i progressi restano nel localStorage del browser.
3) Funzioni incluse: scacchiera interattiva a due giocatori sullo stesso dispositivo, mosse legali, arrocco/en passant/promozione automatica a donna (tramite chess.js), annulla mossa, rotazione, PGN import/export, salvataggio locale, riproduzione delle partite, lezioni introduttive, schede di aperture e contatore progressi.

PUBBLICARE GRATIS
Metodo consigliato: GitHub Pages
- Crea gratuitamente un account su github.com.
- Crea un nuovo repository pubblico chiamato my-chess.
- Carica index.html, style.css, app.js e README.txt nella cartella principale.
- Vai in Settings > Pages.
- In Build and deployment scegli Deploy from a branch.
- Seleziona branch main e cartella /(root), poi Save.
- Dopo la pubblicazione avrai un indirizzo simile a https://TUONOME.github.io/my-chess/
- Ogni modifica caricata su GitHub aggiorna il sito dopo qualche minuto.

Alternativa semplice: Netlify
- Vai su app.netlify.com e crea un account gratuito.
- Trascina la cartella del progetto nell'area di deploy manuale (oppure collega il repository GitHub).
- Netlify genera un URL pubblico gratuito.

NOTE IMPORTANTI
- Il sito è accessibile da browser desktop e mobile; non è un'app installata.
- Il sito non ha ancora account utenti, sincronizzazione cloud, gioco online tra persone, puzzle interattivi, motore Stockfish integrato o valutazioni automatiche. La revisione inclusa riproduce le mosse; per l'analisi da motore puoi esportare il PGN e aprirlo su Lichess.
- Il CDN di chess.js richiede internet; per uso completamente offline bisogna scaricare e includere localmente la libreria.
- Prima di pubblicarlo, prova il sito su Chrome, Firefox, Edge e Safari.
