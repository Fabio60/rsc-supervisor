# RSC Supervisor v0.1 — DEMO

PWA statica, senza dipendenze esterne e senza database. Dati di prova: 3 stations, 6 radios, 6 RU16 (una inizialmente offline). Limiti 16 stations / 32 radios mostrati come obiettivo, non collaudati con un firmware reale. Il simulatore non invia comandi di rete. Gli override modificano soltanto i percorsi logici simulati; le maschere relè del Service sono un test separato, non un modello elettrico della matrice.

## Avvio
- Aprire index.html per la demo locale (l'installazione/offline PWA richiede hosting in contesto sicuro).
- Per installarla: caricare tutti i file nella root di un repository GitHub e attivare Settings > Pages > Deploy from a branch (main, /root). Aprire l'URL HTTPS pubblicato. iPad/iPhone: Safari > Condividi > Aggiungi alla schermata Home. Android: menu Chrome > installa/aggiungi. Desktop: browser compatibile.
- Per test locale: `python3 -m http.server 8000` nella cartella, quindi http://localhost:8000.

## Test rapido
1. Dashboard: allarme RU AUX offline.
2. Control: selezionare CONTROL, cambiare antenna RX o TX, richiedere override; rilasciarlo per tornare ad AUTO.
3. Settings: simulare PTT di STN 1 R1, tornare a Control, riprovare: NACK; disattivare PTT prima di continuare.
4. Settings: simulare feedback fault; controllare Alarms e Interlock; ripristinare il feedback.
5. Service: selezionare SERVICE, Discovery, una RU online, Identify, Isola per test; selezionare output e osservare CMD/FB; Termina Service azzera le maschere demo. Verificare che i comandi siano disabilitati fuori da SERVICE.
6. Settings: simulare Server offline e verificare blocco comandi. Ripristinare la connessione. Tema chiaro/scuro disponibile.

Gli eventi e i dati di simulazione vivono in memoria e si azzerano al reload; tema ed endpoint futuro sono salvati localmente. La UI resta DEMO e non si collega al Server anche se si salva un URL. Il contratto API proposto è in API-CONTRACT.md. L'offline PWA carica l'interfaccia, non consente operazioni hardware.
