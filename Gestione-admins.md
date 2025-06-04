# Sistema di Gestione Admins

Sistema per la gestione degli utenti amministratori da console.

## Prima di iniziare
Entrare nella cartella in cui si ha clonato il progetto (dove si trova il docker-compose.yml) con `cd percorso/ArtigianatoOnline`.

## Comandi Disponibili

### Menù Interattivo
```bash
docker-compose exec backend npm run admin
```
_NB: In caso non funzioni, provare con `sudo` o `docker compose` al posto di `docker-compose`_

Avvia il menù interattivo console con tutte le funzionalità:
- Creazione nuovi admin
- Promozione utenti esistenti ad admin
- Lista di tutti gli admin
- Attivazione/disattivazione admin
- Rimozione privilegi admin

**Requisiti:**
- Email (serve per il login nel frontend)
- Password di minimo 8 caratteri
- Username (tra virgolette se con caratteri speciali)

### Scenario 2: Gestione Completa
```bash
# Avvia il sistema interattivo
npm run admin

# Seguire il menu:
# 1. Crea nuovo utente admin
# 2. Promuovi utente esistente ad admin
# 3. Lista tutti gli admin
# 4. Disattiva utente admin
# 5. Attiva utente admin
# 6. Rimuovi privilegi admin
# 0. Esci
```
