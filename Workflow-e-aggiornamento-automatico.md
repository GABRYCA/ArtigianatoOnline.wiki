# Workflow Github (actions) e aggiornamento automatico

La repository include un file git Workflow Github che funziona tramite Actions.

I compiti del workflow sono:
- Il merge automatico delle modifiche applicate al Backend e Frontend nel branch di Deployment.
- Lo spegnimento, pull, e riavvio automatico con le modifiche su una VPS (se impostata).

Questo file di workflow richiede di settare un paio di Secrets and variables (variabili d'ambiente.

## Settaggio variabili workflow:
- Aprire la repository.
- Entrare in Settings dal menù in alto.
- Aprire il menù a tendina "Secrets and variables" e cliccare su "Actions".
- Premere "New repository secret" e aggiungere:
  - `PROJECT_PATH`, e come value impostare il percorso alla cartella in cui avete clonato la repository (Eg. `cd ArtigianatoOnline`, poi `pwd` e stamperà a console il percorso assoluto che dovete mettere.
  - `VPS_HOST`, e come value l'indirizzo IP alla VPS.
  - `VPS_SSH_PRIVATE_KEY`, e come value la chiave privata SSH per accedere alla VPS.
  - `VPS_SSH_USER`, e come value il nome utente che usate per accedere con la chiave SSH.

Eseguite una commit e verificate se funziona il workflow dalla tab "Actions", dovreste vedere prima un merge automatico e a seguito un Deploy.

## Errori comuni

In caso di errori, verificare i log delle Actions.
Solitamente questi avvengono a causa di:
- `PROJECT_PATH`, percorso errato. Deve essere un percorso assoluto alla cartella del progetto sulla VPS.
- `VPS_HOST errato`, deve essere l'indirizzo IP a cui accedete di solito con SSH.
- `VPS_SSH_PRIVATE_KEY` errato, attenti quando fate copia incolla, non aggiungete spazi.
- `VPS_SSH_USER`, spesso si sbaglia utente, verificare sia quello giusto.