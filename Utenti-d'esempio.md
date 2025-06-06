# Utenti d'esempio

Il seeding offre diversi utenti d'esempio con cui iniziare.

### Artigiani:
```
anna.rossi@artigianato.it
passwordArtigiano1
Negozio: Creazioni di Anna

marco.verdi@artigianato.it
passwordArtigiano2
Negozio: Legno Vivo
```

### Clienti:
```
luca.bianchi@email.com
passwordCliente1

sara.neri@email.com
passwordCliente2
```

### Admin:
```
admin@artigianato.it
passwordAdmin123
```

Lo script di seeding è disponibile nel branch backend -> scripts -> `seed.js`, in caso di necessità modificarlo e poi rieseguire la procedura di seeding (`clear` e poi `seed`).
Attenzione! Il clear e il seeding possono portare a perdite di dati/duplicazione. 

### Esecuzione clear:
`docker-compose exec backend npm run clear`

### Esecuzione seeding:
`docker-compose exec backend npm run seed`

Aggiungere ai comandi `sudo` in caso di necessità, oppure usare `docker compose` al posto di `docker-compose` in base alla propria versione di Docker installata.