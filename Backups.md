# Esecuzione Backup Manuale

I backup possono essere eseguiti manualmente tramite script apposito: `backup.sh`

### Comandi:
- Innanzitutto, entrare nella cartella del progetto in cui è presente il `backup.sh` con `cd cartella`.
- Rendere lo script eseguibile con `sudo chmod +x backup.sh`.
- Eseguire lo script con `sudo ./backup.sh`.
- A seguito dell'esecuzione, una cartella backup sarà creata contenente un backup dei volumi e componenti più importanti del progetto.
- Rimuovere il file `backup.sh` con `rm backup.sh` per permettere a `git pull` (del workflow e update automatico) di funzionare normalmente, altrimenti, andrà in conflitto (un file eseguibile è considerato diverso da un file normale per git). Se servisse ancora prima di un qualsiasi aggiornamento, recarsi alla repository nel branch deployment, copiare il file `backup.sh`, entrare nella cartella della VPS dov'è presente il `docker-compose.yml` e fare `nano backup.sh` e incollare il contenuto, poi CTRL-X e Y per salvare.