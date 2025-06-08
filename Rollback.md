# Come eseguire un Rollback
In caso di malfunzionamenti a seguito di una commit su GIT, è possibile eseguire un rollback allo stato precedente.

Prima di eseguire il rollback, si consiglia di individuare il codice della commit precedente a quella che ha recato problemi, un metodo è il seguente:
```
git log
```
Stamperà a console una list delle commit, copiare il codice di una precedente funzionante e proseguire.

```
git revert codice
```

Fare un git push dello stato precedente:
```
git push origin deployment
```
Nota: deployment è il branch usato in questo progetto di default. Se si avesse creato un altro branch di deployment, usate quello.

Questo dovrebbe anche attivare una github action automatica (con workflow), nello specifico rilancerà docker compose con le modifiche precedenti.

## Riavvio manuale
In altre casistiche, potrebbe essere necessario riavviare manualmente il progetto, quindi eseguire i seguenti comandi:
```
git pull origin deployment
sudo docker compose down --remove-orphans
sudo docker compose up -d --build
```
Come nella nota precedente, cambiare deployment con il branch in uso se necessario.
Inoltre, variare tra con e senza `sudo` il comando e `docker compose` o `docker-compose` in base alla versione installata di Docker.
