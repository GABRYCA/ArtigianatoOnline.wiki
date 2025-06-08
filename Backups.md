# Esecuzione Backup Manuale

I backup possono essere eseguiti manualmente tramite script apposito: `backup.sh`

### Backup:
- Innanzitutto, entrare nella cartella del progetto in cui è presente il `backup.sh` con `cd cartella` (solitamente la root, `cd ArtigianatoOnline`).
- Rendere lo script eseguibile con `sudo chmod +x backup.sh`.
- Eseguire lo script con `sudo ./backup.sh`.
- A seguito dell'esecuzione, una cartella backup sarà creata contenente un backup dei volumi e componenti più importanti del progetto.
- Rimuovere il file `backup.sh` con `rm backup.sh` per permettere a `git pull` (del workflow e update automatico) di funzionare normalmente, altrimenti, andrà in conflitto (un file eseguibile è considerato diverso da un file normale per git). Se servisse ancora prima di un qualsiasi aggiornamento, recarsi alla repository nel branch deployment, copiare il file `backup.sh`, entrare nella cartella della VPS dov'è presente il `docker-compose.yml` e fare `nano backup.sh` e incollare il contenuto, poi CTRL-X e Y per salvare.

### Ripristino:
- Creare una nuova cartella (`mkdir nuovonome`) e spostarci dentro il file `ripristino.sh` contenuto nella root del progetto (`mv ripristino.sh /percorso_nuova_cartella`).
- Copiare percorso assoluto ad un backup (il percorso che si ottiene con PWD, esempio: `/home/gca/backups/2025-06-07_12-30-00`).
- Rendere lo script eseguibile con `sudo chmod +x ripristino.sh`.
- Eseguire lo script con `sudo ./ripristino.sh`.
- A seguito dell'esecuzione del ripristino, si consiglia di aggiornare il PATH del workflow su Github con il percorso assoluto alla nuova directory. Cancellare il file `ripristino.sh` con `rm ripristino.sh` per prevenire errori di `git pull`, e controllare che il progetto funzioni normalmente.

NB: Sarebbe da terminare il progetto docker compose precedente con `docker compose down` (con `sudo` se necessario) mentre si è all'interno della vecchia cartella. Per prevenire conflitti tra vecchio e nuovo deployment ripristinato.
