# Unit e Integration Testing
Oltre ad una pagina di status a https://tuodominio.tld/status.html (eg. https://artigianato.anonymousgca.eu/status.html), sono disponibili dei test per il backend.

**ATTENZIONE! Questi test sono distruttivi per database pre-esistenti, quindi si consiglia di eseguirli in un ambiente separato oppure prima di mettere il progetto in produzione.**

***


### Esecuzione
- Entrare nella cartella in cui si ha clonato il progetto e si ha il proprio docker-compose.yml e .env settati (di solito, `cd ArtigianatoOnline`.
- Ripulire il database con `docker-compose exec backend npm run clear` (usare `sudo` se necessario, `docker compose` se si stia usando una versione più recente di docker).
- Eseguire i test con `docker-compose exec backend npm run test` (usare `sudo` se necessario, `docker compose` se si stia usando una versione più recente di docker), verranno eseguiti i test e stampati in console i risultati.

### Dopo i test
- Se si vuole ritornare ad avere un database pulito (che i test dovrebberò già lasciare ma per sicurezza, ripurirlo manualmente), eseguire di nuovo
  - `docker-compose exec backend npm run clear` (usare `sudo` se necessario, `docker compose` se si stia usando una versione più recente di docker).
- Se si volessero reimpostare utenti di default e prodotti d'esempio, avviare il seeding:
  - `docker-compose exec backend npm run seed` (usare `sudo` se necessario, `docker compose` se si stia usando una versione più recente di docker).

### Lista comandi completa disponibili per il backend:
```console
docker-compose exec backend npm run setup-db # Setup del database, avviato automaticamente al primo avvio.
docker-compose exec backend npm run seed # Seeding con dati d'esempio, solitamente avviato automaticamente al primo avvio.
docker-compose exec backend npm run clear # Ripulisce il database da tutti i dati.
docker-compose exec backend npm run test # Avvio dei test (ATTENZIONE! Comando distruttivo, resetta il database! Ci sarà una perdita dei dati).
docker-compose exec backend npm run admin # Console interattiva per la gestione degli admins.
```