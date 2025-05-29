# Installazione su VPS (Ubuntu)

### Compilazione .env.
Un `.env.example` è provvisto, rinominare in `.env` e modificare i campi:

```.env
DB_HOST=artigianato.dominio.tld # Modificare con il dominio dal quale si voglia raggiungere il sito
DB_PORT=5432 # Non modificare (tranne in caso di conflitti)
DB_USER=artigianato # Non modificare (tranne in caso di conflitti)
DB_PASSWORD=password # Modificare con una password sicura a scelta
DB_NAME=artigianato_db # Non modificare (tranne in caso di conflitti)

JWT_SECRET=JWT_SECRET # Sostituire con un JWT Secret, generabile online o da terminale (esempio: https://jwtsecret.com/generate)

DOMAIN_NAME=artigianato.anonymousgca.eu # Modificare con il dominio dal quale si voglia raggiungere il sito, questo sarà usato per generare anche un certificato SSL
LETSENCRYPT_EMAIL=anonymousgca@anonymousgca.eu # Email per SSL Letsencrypt (Inserire la propria email).

NODE_ENV=production # Supporto a "development" mode, ma si consiglia di lasciare "production".
```

### Records DNS
- Aprire la propria pagina dei DNS (Esempio, sezione DNS su Cloudflare).
![cloudflare-dns](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/cloudflare-1.png?raw=true)
- Creare un A record che punti all'indirizzo della VPS con il dominio che si vuole usare.
![cloudflare-dns-record](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/cloudflare-2.png?raw=true)
- Creare (per sicurezza) un secondo A record per lo swagger, per esempio "name": swagger e IPv4: indirizzo della vps.
![cloudflare-dns-record-swagger](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/cloudflare-3.png?raw=true)

### Deployment
- Entrare sulla propria VPS tramite SSH. Windows supporta SSH direttamente dalla console (oppure usare un terminale custom come Termius).
  - Azure durante la creazione crea chiavi pubbliche e private, usarle per l'accesso con il proprio utente.
- Installare git (se non lo si abbia già installato, `sudo apt update && sudo apt install git`).
- Clonare branch deployment: `git clone -b deployment link_alla_repository`.
- Aprire cartella: `cd ArtigianatoOnline` (o dove sia stata clonata).
- Se non avevate compilato prima il vostro `.env`, ora è il momento di farlo.
- Se non avevate installato docker e docker compose, ora è il momento di farlo (Guida [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)).
- Eseguire il comando d'installazione: `sudo docker-compose up -d --build` o `sudo docker compose up -d --build` (varia da versione a versione di docker e compose).
- I servizi saranno avviati, includendo un frontend, backend, database con dati d'esempio e Nginx Proxy Manager.
- Procedere con il settaggio di [Nginx Proxy Manager](#nginx-proxy-manager).

### Nginx Proxy Manager:
- Andare all'indirizzo: `http://indirizzo_o_dominio:81`
- Credenziali (Di default, cambiarle con le successive consigliate o a piacere):
```txt
email: admin@example.com
password: changeme
```
- Credenziali (Consigliate):
```txt
Full Name: Artigianato
Nickname: Admin
email: anonymousgca@anonymousgca.eu
password: PasswordArtigianato2025!
```
- Cliccare "Hosts" -> "Proxy Hosts" -> "Add Proxy Host"
  - Aggiungere il dominio (esempio: `artigianato.anonymousgca.eu`), Forward Hostname/IP: `frontend_nginx`. Forward Port: `80`. Attivare "Cache Assets" e "Block Common Exploits".
  - Passare alla tab **SSL**, premere su "None" e "Request a new SSL Certificate". Attivare "Force SSL" e "HTTP/2 Support". Attivare "I agree to the Let's Encrypt Terms of Service".
  - Premere "Save" e attendere che il certificato venga generato. Se tutto va a buon fine, il dominio sarà visibile in verde.
![nginx-proxy-1](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/nginx-1.png?raw=true)
- Cliccare sui tre puntini a destra del dominio e premere "Edit". Entrare nella tab "Custom locations" e premere "Add location", Define location: `/api`, Forward Hostname/IP: `backend_node`, Forward Port: `3000`.
  - Premere l'icona dell'ingranaggio a destra e aggiungere le seguenti righe:
```txt
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Port $server_port;
```
  - Premere "Save".
![nginx-proxy-2](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/nginx-2.png?raw=true)
- **SWAGGER**:
  - (In caso non lo si abbia già fatto prima) Creare un A Record con il nome `swagger` che punti all'indirizzo della VPS.
  - Tornare all'indirizzo: `http://indirizzo_o_dominio:81`
  - Cliccare "Hosts" -> "Proxy Hosts" -> "Add Proxy Host"
  - Aggiungere il dominio (esempio: `swagger.dominio.tld`, sostituire con il proprio), Forward Hostname/IP: `backend_node`. Forward Port: `3000`. Attivare "Cache Assets" e "Block Common Exploits".
![nginx-proxy-swagger](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/nginx-3.png?raw=true)
  - Passare alla tab **SSL**, premere su "None" e "Request a new SSL Certificate". Attivare "Force SSL" e "HTTP/2 Support". Attivare "I agree to the Let's Encrypt Terms of Service".
  - Premere "Save" e attendere che il certificato venga generato. Se tutto va a buon fine, il dominio sarà visibile in verde.
![nginx-proxy-swagger-ssl](https://github.com/GABRYCA/ArtigianatoOnline/blob/deployment/Deployment/img/nginx-4.png?raw=true)