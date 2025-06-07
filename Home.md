# Documentazione Artigianato Online

### Requisiti:
- Una piattaforma cloud che supporti docker e deployment con docker compose OPPURE una VPS (Azure per esempio).
- RAM: 1GB (Testato con un Raspberry Pi Zero 2w con 512MB e funziona, ma si consiglia più RAM come 1GB su Azure).
- OS: Linux Ubuntu 22.04 o più recenti (Oppure uno spazio Docker Container).
- Docker e Docker Compose installati.
- Un dominio .tld (eg: [anonymousgca.eu](https://anonymousgca.eu)).
- Conoscenze di base di manipolazione dei DNS (eg: con Cloudflare).

## Strumenti utilizzati:
- Docker e Docker Compose
- PostgreSQL
- Nginx (E Nginx Proxy Manager in modalità Reverse Proxy)
- Express.js (Backend)
- Node.js (Backend)
- Bootstrap 5.3 e jQuery (Frontend)

## Installazione:
- [VPS](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Installazione-su-VPS-(Ubuntu))
- Cloud con supporto Docker

## API:
L'API è disponibile in forma di Swagger con standard OpenAPI 3.0.0.
A seguito dell'installazione, se si hanno settati i DNS e Nginx Proxy Manager correttamente, sarà su: [https://swagger.dominio.tld/api-docs](https://swagger.dominio.tld/api-docs).
Le chiamate all'API possono essere fatte direttamente ai diversi endpoints /api, eg: [https://swagger.dominio.tld/api/products](https://swagger.dominio.tld/api/products).

Demo: [Swagger](https://artigianato.anonymousgca.eu/api-docs)

#### Principali Endpoints:

### Autenticazione
| Metodo | Endpoint | Descrizione | Accesso  |
|--------|----------|-------------|----------|
| `POST` | `/api/auth/register` | Registrazione nuovo utente | Pubblico |
| `POST` | `/api/auth/login` | Login con credenziali | Pubblico |
| `POST` | `/api/auth/verify-token` | Verifica Token | Pubblico |

### Utenti
| Metodo | Endpoint | Descrizione | Accesso |
|--------|----------|-------------|---------|
| `GET` | `/api/users` | Lista di tutti gli utenti | Admin |
| `GET` | `/api/users/:id` | Dettagli di un utente specifico | Admin o utente stesso |
| `PUT` | `/api/users/:id` | Aggiorna profilo utente | Admin o utente stesso |
| `PUT` | `/api/users/:id/changepassword` | Aggiorna la password utente | Admin |
| `PUT` | `/api/users/:id/adminupdate` | Modifica utente (inclusi campi protetti) | Admin |
| `DELETE` | `/api/users/:id` | Elimina utente | Admin |


### Categorie
| Metodo | Endpoint | Descrizione | Accesso |
|--------|----------|-------------|---------|
| `GET` | `/api/categories` | Lista categorie | Pubblico |
| `GET` | `/api/categories/:id` | Dettagli categoria | Pubblico |
| `POST` | `/api/categories` | Crea nuova categoria | Admin e Artigiani |
| `PUT` | `/api/categories/:id` | Aggiorna categoria | Admin e Artigiani |
| `DELETE` | `/api/categories/:id` | Disattiva categoria | Admin |

### Prodotti
| Metodo | Endpoint | Descrizione | Accesso |
|--------|----------|-------------|---------|
| `GET` | `/api/products` | Lista prodotti attivi con filtri | Pubblico |
| `GET` | `/api/products/:id` | Dettagli singolo prodotto | Pubblico |
| `POST` | `/api/products` | Crea nuovo prodotto | Artigiano |
| `PUT` | `/api/products/:id` | Aggiorna prodotto | Admin o Artigiano proprietario |
| `DELETE` | `/api/products/:id` | Disattiva prodotto | Admin o Artigiano proprietario |

### Ordini
| Metodo | Endpoint | Descrizione | Accesso |
|--------|----------|-------------|---------|
| `GET` | `/api/orders` | Lista ordini | Cliente (propri), Admin (tutti), Artigiano (propri) |
| `GET` | `/api/orders/:id` | Dettagli ordine | Cliente (propri), Admin (tutti), Artigiano (coinvolto) |
| `POST` | `/api/orders` | Crea nuovo ordine | Cliente |
| `PUT` | `/api/orders/:id/status` | Aggiorna stato ordine | Cliente (solo cancel), Artigiani (in modo limitato), Admin (tutti gli stati) |

### Pagamenti
| Metodo | Endpoint | Descrizione | Accesso |
|--------|----------|-------------|---------|
| `GET` | `/api/payments` | Lista pagamenti con filtri | Admin |
| `GET` | `/api/payments/:id` | Dettagli singolo pagamento | Admin |
| `GET` | `/api/payments/order/:order_id` | Pagamento di un ordine specifico | Admin o Cliente proprietario |
| `POST` | `/api/payments` | Registra pagamento per ordine | Admin |

## Database:
PostgresSQL

#### Schema ER:
![Schema ER](https://github.com/GABRYCA/ArtigianatoOnline/blob/database/Database/img/schema.png?raw=true)

### Schema Architetturale:
```
+------------------+      +------------------+      +--------------------+
|     Frontend     | <--> |      Backend     | <--> |      Database      |
|     (Nginx)      |      |     (Node.js)    |      |    (PostgreSQL)    |
+------------------+      +------------------+      +--------------------+
        |                       |                         |
        |                       |                         |
        +-----------------------+-------------------------+
                                |
                                |
                                |
                  +-----------------------------+
                  |    Nginx Proxy Manager      |
                  |      (Reverse Proxy)        |
                  +-----------------------------+
```

## Rollback:
Come eseguire un rollback del progetto ad uno stato precedente: [qui](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Rollback)

## Testing
[Guida](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Testing-(Unit-e-Integration-Testing))

## Backups
[Guida](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Backups#esecuzione-backup-manuale)

## Workflow (aggiornamento automatico)
[Guida](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Workflow-e-aggiornamento-automatico)

## Gestione Admins
[Guida](https://github.com/GABRYCA/ArtigianatoOnline/wiki/Gestione-admins)
