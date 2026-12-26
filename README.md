# Arcana del villaggio

Gioco 3D di magia nel browser: nove scenari, cinquantacinque incantesimi in otto scuole (Ki con la Kamehameha, Jujutsu, Cataclismi, i quattro elementi, arte del legno, Susanoo, 9 Tails ed Egida, l'armatura volante) e cinque boss, fra cui Mahoraga che si adatta agli incantesimi ripetuti. Si gioca da soli o in coop online fino a quattro giocatori, senza account.

## Esplorazione

Tutte le mappe in un mondo solo: si cammina da una terra all'altra senza fermarsi, si sale alle terre del cielo, si scende nel sottosuolo e si viaggia dalla carta grande. Per ora si gioca da soli.

## Siderite

Scuola con la corazza di ferro caduto dal cielo, la spada a catena elettrica e il fucile: dieci incantesimi. La corazza si indossa scegliendo la scuola.

## I reami dei boss

Cinque delle nove mappe sono i reami dei boss: Regno dell'Eclisse (Vespero), Terre del Sole Spezzato (Meridio), Valle della Luna Rossa (Nerath), Santuario della Ruota (Mahoraga) e Metropoli invasa (Thanos).

- In ogni reame cinque sigilli, segnati da colonne di luce, rialzano il castello un pezzo alla volta. A castello completo si apre il cerchio che evoca il boss.
- Si aggirano 40 tipi di nemici, sempre più forti a ogni sigillo, e dal terzo sigillo un mini boss.
- Scudo (X o tasto destro), schivata (C) e pozione (G) funzionano anche qui. Chi cade si rialza al portale.
- In coop nemici, sigilli e castelli sono gli stessi per tutta la stanza.
- I sigilli trovati restano finché la pagina è aperta.

## L'armatura Egida

H (o la scuola Egida) fa arrivare l'armatura un pezzo alla volta; Spazio salta l'animazione. Spazio a mezz'aria fa volare, guardando su e giù si sale e si scende, Shift accelera e Spazio due volte fa atterrare. Gli otto incantesimi: Palmi di luce, Sciame di dardi, Scheggia esplosiva, Ariete a reazione, Lucciole abbaglianti, Meteora, Raggio del cuore e Bastione semovente, un'armatura gigante che cade dal cielo e si guida dall'interno. H toglie l'armatura.

## Giocare in coop

1. Premi **Gioca in coop** (o **P** durante il gioco) e crea una stanza.
2. Copia il link di invito e mandalo agli amici, oppure detta il codice.

I browser dei giocatori si collegano direttamente tra loro (WebRTC). Il servizio pubblico di PeerJS serve solo a farli incontrare. Chi è nella stessa stanza può risalire all'indirizzo IP degli altri.

## Comandi

WASD per muoversi, Shift per correre, Spazio per saltare, mouse per mirare, 1-0 e F per gli incantesimi, Q per cambiare scuola, H per l'armatura volante, E per usare oggetti, animali e sigilli, B per i boss, T per le mappe, N per l'ora del giorno, O per le impostazioni.

Con un controller (Xbox, PlayStation, Switch Pro o compatibile): levette per muoversi e mirare, grilletto destro per lanciare, dorsale sinistro per la ruota degli incantesimi, Menu per comandi e opzioni. Collegalo e premi un tasto qualsiasi.

## Impostazioni

Si aprono con **O**, con il pulsante in alto, dalla schermata iniziale, dalla pausa dei boss e dal menu del controller. Da soli il gioco si ferma mentre sono aperte.

- **Audio**: volume generale e dei compagni, muto, silenzio quando si cambia finestra.
- **Video**: schermo intero, risoluzione, ombre, limite e contatore di FPS, campo visivo, luminosità, scossa e lampi.
- **Gioco**: sensibilità e asse del mouse, distanza della telecamera, corsa, mirino, suggerimenti, numeri dei danni.
- **Tasti**: due caselle per ogni azione, anche con i pulsanti del mouse.
- **Controller**: sensibilità, zona morta, assi, levette scambiate, vibrazione e pulsanti riassegnabili.

Le scelte restano salvate nel browser.

## Librerie

- [three.js](https://threejs.org) r128, licenza MIT
- [PeerJS](https://peerjs.com) 1.5.5, licenza MIT
