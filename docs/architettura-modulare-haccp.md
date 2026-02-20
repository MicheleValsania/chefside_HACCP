# Architettura modulare HACCP (non monolitica)

## Visione prodotto
Suite di applicazioni specializzate, ognuna autonoma sul dominio, con integrazione tramite API/eventi:

1. **App Fiches Techniques / Allergeni / Food Cost**
2. **App Tracciabilità / Ciclo di vita prodotti / Trasformazioni & Conservazioni / Etichette**
3. **App Temperature Frighi (con OCR in prima fase)**

## Repository sorgente e strategia di prodotto (input attuali)

### Repository condivisi
- **Fiches/Allergeni/Food Cost**
  - Repo: `https://github.com/MicheleValsania/fiches-recettes.git`
  - Branch di riferimento: `tournels`
- **Tracciabilità/Ciclo vita/Etichette**
  - Repo: `https://github.com/MicheleValsania/chefside_track.git`
  - Branch di riferimento: `release/railway-safe-01`

### Modelli business da supportare
- **App Fiches**: doppio canale di distribuzione
  1. versione deploy locale (prezzo politico)
  2. versione per uso interno personale (gestione punti ristoro campeggio)
- **App Tracciabilità**: impostazione mobile-first SaaS con abbonamento e freemium aggressivo.

Implicazioni architetturali immediate:
- Feature flags / configurazione per differenziare capability tra edizioni.
- Billing e limiti d'uso isolati per app (soprattutto per Tracciabilità SaaS).
- Packaging/deployment separati (local-first vs cloud managed) mantenendo gli stessi contratti API/evento.

## Principi architetturali
- **Domain-first**: un bounded context per app.
- **Database per servizio**: nessun DB condiviso tra app.
- **Integrazione asincrona** con event bus + API sincrone minime.
- **Identity unificata** (SSO/RBAC) per esperienza coerente.
- **Audit trail** standardizzato e immutabile in ogni app.

## Mappa dei domini

### 1) Fiches/Allergeni/Food Cost
Responsabilità:
- Ricette e semilavorati
- Anagrafica ingredienti
- Matrice allergeni
- Calcolo costo teorico e marginalità

Eventi pubblicati (esempi):
- `recipe.created`
- `recipe.updated`
- `allergen.matrix.updated`
- `recipe.cost.updated`

Dipendenze:
- Consuma prezzi/lotti dall'app Tracciabilità (facoltativo per costo reale)

### 2) Tracciabilità/Ciclo vita/Etichette
Responsabilità:
- Ricevimento merci e lotti
- Trasformazioni (lotto in -> lotto out)
- Conservazioni (abbattimento, congelamento, shelf-life)
- Rintracciabilità avanti/indietro
- Stampa etichette

Eventi pubblicati (esempi):
- `lot.received`
- `lot.transformed`
- `lot.expiry.updated`
- `label.printed`

Dipendenze:
- Consuma ricette/componenti da Fiches per trasformazioni standard

### 3) Temperature Frighi (OCR-first)
Responsabilità:
- Acquisizione immagine display/registro
- OCR lettura temperatura/data/ora
- Validazione soglie HACCP
- Apertura deviazioni e azioni correttive

Eventi pubblicati (esempi):
- `fridge.temperature.captured`
- `fridge.temperature.out_of_range`
- `fridge.alert.acknowledged`

Dipendenze:
- Consuma anagrafiche frighi/soglie da configurazione centralizzata

## Componenti condivisi minimi (platform)
- **Identity & Access** (tenant, utenti, ruoli)
- **Organization Registry** (sedi, reparti, attrezzature)
- **Notification Hub** (email/push/whatsapp in futuro)
- **Document Store** (allegati e PDF)
- **API Gateway** (routing, authz, rate limiting)

> Nota: questi componenti restano “piattaforma”, non business monolite.

## Strategia integrazione consigliata
- **Sincrono (REST/GraphQL)** per query immediate UX-critical.
- **Asincrono (event bus)** per propagare cambiamenti tra domini.
- **Outbox pattern** in ogni servizio per affidabilità eventi.
- **Idempotency key** su consumer per evitare duplicati.

## Dati e ownership (esempio)
- Ingredienti/ricette/allergeni/costi -> owner App Fiches
- Lotti/trasformazioni/scadenze/etichette -> owner App Tracciabilità
- Rilevazioni termiche/alert/deviazioni -> owner App Temperature
- Utenti/ruoli/sedi -> owner Platform

## Roadmap tecnica suggerita

### Fase 0 - Fondazioni
- SSO/RBAC multi-tenant
- API gateway
- Event broker (es. RabbitMQ/Kafka)
- Standard eventi + naming + versioning

### Fase 1 - App Temperature OCR (quick win compliance)
- Upload/scatto foto
- OCR pipeline
- Soglie e alert
- Registro esportabile PDF

### Fase 2 - App Tracciabilità
- Lotti in ingresso
- Trasformazioni e conservazioni
- Etichette con QR
- Ricerca rintracciabilità

### Fase 3 - App Fiches/Allergeni/Food Cost
- Recipe management
- Matrice allergeni
- Calcolo food cost teorico
- Integrazione costi reali da lotti

## OCR frighi: baseline funzionale
- Input: foto display/termometro/registro
- Pre-processing: crop, contrasto, denoise
- OCR engine con confidence score
- Regole di validazione:
  - confidence minima
  - plausibility range (es. -30°C / +30°C)
  - duplicati temporali
- Se confidence bassa -> workflow di conferma operatore
- Log completo immagine + estrazione + operatore

## KPI minimi per ogni app
- Tempo medio compilazione task
- % record validi al primo inserimento
- # non conformità aperte/chiuse
- Tempo medio chiusura NC
- Copertura compilazioni previste vs effettive

## Decisioni ancora da chiudere
1. Single-tenant iniziale o multi-tenant da subito?
2. Event broker scelto (RabbitMQ vs Kafka)?
3. Stack frontend unico (design system condiviso) o indipendente?
4. Livello isolamento dati tra app (solo API o data mesh read model)?
5. OCR on-device, server-side, o ibrido?
6. Policy retention immagini OCR (privacy + audit)?

## Prossimo passo (allineamento cross-repository)
Per completare la progettazione tecnica in modo affidabile serve un passaggio di discovery sui 2 repository esterni:
- mappa entità/DB reali per branch indicati
- endpoint/API già disponibili
- moduli auth, tenancy e ruoli già implementati
- workflow mobile esistenti (soprattutto in Tracciabilità)

Con tali evidenze si potrà pubblicare una v2 del documento con:
- contract-first APIs (OpenAPI/event schema)
- integration matrix repo-to-repo
- migrazione incrementale senza regressioni tra versioni locali e SaaS
