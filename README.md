# Gara da Tre

Un gioco di tiro da tre punti in 3D che gira nel browser, anche sul telefono. Si gioca un torneo a tre turni in un palazzetto di notte: cinque postazioni lungo l'arco, venticinque palloni e sessanta secondi per battere l'avversario.

## Come giocare

Una volta attivato GitHub Pages (vedi sotto), il gioco è all'indirizzo:

https://mikeflower.github.io/TiriDaTre/

Si può anche scaricare `index.html` e aprirlo con un doppio clic: tutto il gioco sta in quel file. Serve però la connessione a internet, perché la libreria 3D e i caratteri arrivano da una CDN.

## Comandi

Funzionano allo stesso modo con il dito e con il mouse.

| Gesto | Azione |
| --- | --- |
| Trascina verso l'alto | potenza: più lungo è il gesto, più forte è il tiro. Fermati quando l'anello attorno al pallone è sul verde |
| Rilascia | il tiro parte nella direzione della freccia sopra il pallone, che oscilla da sola da sinistra a destra. Rilascia quando passa sulla fascia verde |
| Tasto con l'altoparlante | suono sì/no |

## Regole

- **Torneo a tre turni.** In ogni turno c'è un avversario con un punteggio da superare: Tano "Fionda" Ferri con 10 punti, Lele "Retina" Marra con 15, Nino "Il Professore" Arco con 20. Il pareggio non basta. Se perdi puoi riprovare lo stesso turno.
- **Cinque postazioni**, dall'angolo sinistro all'angolo destro, con un carrello da cinque palloni ciascuna. Il cronometro parte da 60 secondi.
- **Pallone bonus**: l'ultimo pallone di ogni carrello è bicolore e vale 2 punti.
- **In fiamme**: dopo tre canestri di fila i punti valgono doppio finché non sbagli.
- **La freccia della mira accelera a ogni turno**: impiega 1,3 secondi per passare da un lato all'altro nel primo turno, 0,95 in semifinale e 0,7 in finale. In semifinale e in finale anche la fascia verde della potenza è un po' più stretta.

## Cosa c'è nel gioco

- Misure FIBA: linea da tre a 6,75 m, ferro a 3,05 m, tabellone 1,80 × 1,05 m.
- Fisica del pallone con rimbalzi sul ferro, sul tabellone e sul parquet.
- Retina che si allunga quando la palla entra, poi scatta verso l'alto e oscilla nella direzione del tiro.
- Rallentatore quando il pallone bonus sta per entrare.
- Tabellone a LED, cronometro sopra il canestro, pubblico sugli spalti e scritte che scorrono.
- Effetti sonori generati dal browser, senza file audio.
- Il record personale e il numero di tornei vinti restano salvati nel browser.

## Pubblicare con GitHub Pages

1. Nel repository apri **Settings → Pages**.
2. In **Build and deployment** scegli **Source: Deploy from a branch**.
3. Seleziona il ramo `main` e la cartella `/ (root)`, poi **Save**.

Dopo un paio di minuti il gioco è online all'indirizzo indicato sopra.

## Crediti

La grafica 3D usa [three.js](https://threejs.org/) r128 (licenza MIT), caricato da cdnjs. Il parquet, il pubblico, il pallone e le scritte sono disegnati dal codice, senza immagini. I caratteri Big Shoulders Display, Barlow e Barlow Condensed arrivano da Google Fonts (licenza SIL Open Font License).
