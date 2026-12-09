# RSC Control API — proposta v0.1 (non implementata)

Il firmware RSC rimane l'unica autorità. Il client non invia UDP alle RU né calcola i relè fisici. Gli endpoint qui riportati sono una proposta, da confrontare con il codice Teensy 4.1 / QNEthernet esistente prima di implementarli. HTTPS/WSS possono essere terminati da un gateway LAN autenticato, se non disponibili sul Teensy; nessun port forwarding pubblico. Il gateway non sostituisce le protezioni RSC. La PWA v0.1 non effettua alcuna chiamata reale.

## Stato e sincronizzazione

- `GET /api/v1/capabilities`: apiVersion, controllerId, firmware, feature flags, ruTypes, role.
- `GET /api/v1/snapshot`: controllerId, bootId, revision, timestamp, stations[], radios[], units[], interlocks[], alarms[], profileVersion.
- `WSS /api/v1/events`: snapshot revision + delta sequenziali, heartbeat, eventi allarme e risultato operazioni. Su salto di revisione, reboot o perdita connessione, nuovo snapshot; disabilitare i comandi e marcare dati STALE fino alla sincronizzazione.
- Ogni radio: stationId, radioId, band, frequencyHz, rxAntennaId, txAntennaId, PTT, inhibit, overrideRx, overrideTx, resourceOwner. Usare identificativi stabili, non le etichette visuali.
- Ogni unità: deviceId permanente, unitId logico, type, model, capabilities, IP, FW, online, lastSeen, latencyMs, outputCount, validMask, commandMask, feedbackMask, inputMask, errorMask, ownership.

## Comandi

`POST /api/v1/commands` — sessione autenticata, autorizzazione server-side e protezione CSRF/origin. Esempio concettuale:

```json
{"requestId":"uuid","controllerId":"rsc-main","bootId":"boot-1","expectedRevision":123,"type":"OVERRIDE","payload":{"stationId":1,"radioId":2,"band":"20m","path":"RX","antennaId":"20-USA"}}
```

Tipi proposti: SET_ROUTE, OVERRIDE, RELEASE_OVERRIDE, DISCOVER, IDENTIFY, SERVICE_ENTER, SERVICE_EXIT, TEST_OUTPUT, GET_CONFIG, SET_CONFIG. Nessun comando bypass interlock o PTT. Il controllo ordinario non espone SET_OUTPUT grezzo. Il controller deve rivalutare PTT, inhibit, ownership, risorse, mapping, stato feedback, modalità, autorizzazione e revisione al momento dell'esecuzione; richieste scadute/duplicate non rieseguite. ACK di accettazione distinto da conferma finale con feedback; esiti PENDING/APPLIED/REJECTED/FAILED/UNKNOWN, codici espliciti. Timeout: stato sconosciuto, risincronizzare, non ritentare automaticamente una scrittura. Nessuna commutazione offline e nessuna coda di comandi nel service worker.

## Service

Discovery mediato dal controller. Isolamento esclusivo dell'unità dal routing operativo e TX inhibit confermato dal firmware. Token/sessione di manutenzione con scadenza, test su output supportati, durata massima e ripristino fail-safe stabilito dal controller, non dal browser. Verificare che i percorsi dipendenti siano fuori servizio e che tutte le RU siano raggiungibili quando necessario. Configurazione transazionale e lettura di ritorno; eventuali modifiche IP devono prevedere riscoperta per deviceId. Perdita sessione, watchdog e riavvio: policy firmware deterministica e sicura, da validare sul banco. Non assumere che tutti i relè a zero rappresentino sempre uno stato RF sicuro.

## Ruoli

Viewer (monitor), Operator (routing/override), Technician (service), Admin (utenti e configurazione). Le modalità client sono ergonomiche, non sono autorizzazioni. Audit sul Server: utente, requestId, timestamp, target, esito e stato verificato.

## Validazione prima del collegamento reale

Verificare implementazione HTTP/QNEthernet, capacità HTTPS/WSS o gateway, schema reale, eventi e autenticazione; testare PTT attivo durante richiesta, conflitti tra più client, RU offline, feedback discordante, restart, perdita rete, richieste duplicate e scadenza manutenzione. Collegare hardware soltanto dopo collaudo con carichi di prova e TX escluso. Il simulatore adotta regole volutamente semplificate, non rappresenta una validazione dell'interlock fisico.

## Bande del profilo MOAS (proposta v0.3.1)

- Il controller restituisce il catalogo risolto dal profilo MOAS attivo, con profileVersion, stationId, radioId, bandId stabile, label, intervalli LF/UF e antennaId ammessi per RX/TX. Una banda può avere più intervalli; non aggregare intervalli disgiunti in una gamma continua. Le unità di frequenza devono essere esplicite (Hz nella API proposta).
- La PWA mostra solo le bande disponibili per STN/Radio; la selezione manuale invia bandId e revisione del profilo, non una frequenza CAT inventata. Il controller verifica la disponibilità e risolve i percorsi attraverso MOAS, ownership, interlock, PTT e feedback. Al cambio profilo invalidare il catalogo e ricaricare snapshot prima di consentire altri comandi.
- Il catalogo DEMO-MOAS incluso in index.html è un esempio sintetico con 10 bande, intervalli indicativi e assegnazioni RU simulate, non un export del profilo MOAS reale né una dichiarazione delle frequenze autorizzate. Nessuna chiamata LIVE è implementata.
