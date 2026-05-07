# INTEGRATIONS.md — TAK25 Panga harukontori API liidesed

> Repositoorium: [IvarTammela/tak25-branch-bank](https://github.com/IvarTammela/tak25-branch-bank)  
> Tehnoloogia: Node.js 22 + TypeScript + Fastify v5 + SQLite

---

## 1. Liidestatud süsteemid

| Süsteem | Kirjeldus |
|---|---|
| **API klient (kasutaja)** | Postman, curl, brauser või muu HTTP-klient, mis kutsub harukontori API-t |
| **Swagger UI** | Integreeritud Fastify `@fastify/swagger` + `@fastify/swagger-ui` kaudu; saadaval aadressil `http://<PANGA_AADRESS>/docs` |
| **SQLite andmebaas** | Iga teenus (kasutajad, kontod, ülekanded, Keskpank) kasutab eraldi `.db` faili `better-sqlite3` kaudu |
| **Keskpanga API** | `https://test.diarainfra.com/central-bank/api/v1` — panga registreerimine, heartbeat, pankade nimekiri, valuutakursid |
| **Teised harukontorid** | Teiste pankade harukontori API-d — vastastikune konto otsing ja pankadevaheliste ülekannete edastamine |
| **API Gateway** | Sisemine Fastify-põhine pöördpuhverserver (port 8081), mis suunab päringuid mikroteenuste vahel |

Rakendus töötab kahes režiimis:
- **Monoliit** (`src/server.ts`) — kõik teenused ühes protsessis, arenduseks
- **Mikroteenused** — viis iseseisvat teenust eraldi portidel (8081–8085)

---

## 2. Integratsioonipunktid

### 2.1 Kasutajad ja autentimine

| Endpoint | Meetod | Auth | Kirjeldus |
|---|---|---|---|
| `/api/v1/users` | `POST` | Puudub | Kasutaja registreerimine; tagastab API võtme päises `x-api-key` |
| `/api/v1/users/:userId` | `GET` | Bearer token | Kasutaja profiili pärimine |
| `/api/v1/auth/tokens` | `POST` | Puudub | `userId` + `apiKey` vastu Bearer tokeni vahetus |

### 2.2 Kontod

| Endpoint | Meetod | Auth | Kirjeldus |
|---|---|---|---|
| `/api/v1/users/:userId/accounts` | `POST` | Bearer token | Uue konto loomine |
| `/api/v1/users/:userId/accounts` | `GET` | Bearer token | Kasutaja kontode nimekiri |
| `/api/v1/accounts` | `GET` | Puudub | Kõigi kontode nimekiri (pankadevaheliseks otsinguks) |
| `/api/v1/accounts/:accountNumber` | `GET` | Puudub | Konto andmete pärimine kontonumbri järgi |
| `/api/v1/accounts/:accountNumber/deposit` | `POST` | Bearer token | Raha sissemakse kontole |

### 2.3 Ülekanded

| Endpoint | Meetod | Auth | Kirjeldus |
|---|---|---|---|
| `/api/v1/transfers` | `POST` | Bearer token | Ülekande algatamine (pangasisene või pankadevaheline) |
| `/api/v1/transfers/:transferId` | `GET` | Bearer token | Ülekande staatuse pärimine |
| `/api/v1/users/:userId/transfers` | `GET` | Bearer token | Kasutaja ülekannete ajalugu |
| `/api/v1/transfers/receive` | `POST` | JWT ES256 | Sissetuleva pankadevahelise ülekande vastuvõtmine |

> Teistele pankadele on saadaval ka lühemad aliased (ilma `/api/v1` eesliiteta):
> - `GET /accounts/:accountNumber`
> - `POST /transfers/receive`

### 2.4 Administratiivne ja süsteem

| Endpoint | Meetod | Auth | Kirjeldus |
|---|---|---|---|
| `/health` | `GET` | Puudub | Tervise kontroll |
| `/api/v1/sync` | `POST` | Puudub | Pankade nimekirja ja valuutakursside sünkroniseerimine Keskpangaga |
| `/api/v1/banks` | `GET` | Puudub | Pankade nimekirja pärimine kohalikust vahemälust |

### 2.5 Keskpanga integratsioon

| Endpoint (Keskpanga pool) | Meetod | Kirjeldus |
|---|---|---|
| `GET /banks` | `GET` | Kõigi registreeritud pankade nimekiri (käivitumisel ja iga 5 min) |
| `POST /banks` | `POST` | Selle harukontori registreerimine Keskpangas |
| `POST /banks/{bankId}/heartbeat` | `POST` | Perioodiline elumärk (iga 10 min) |
| `GET /exchange-rates` | `GET` | Valuutakursside pärimine (iga 5 min) |

---

## 3. Integratsioonimeetodid

### 3.1 Suhtlusprotokoll
Kõik liidesed kasutavad **REST API**-t JSON-formaadis:
- Päringud ja vastused on `Content-Type: application/json`
- HTTP meetodid: `GET`, `POST`
- Kõik vastused sisaldavad asjakohast HTTP staatuskoodi

### 3.2 Kasutaja autentimine — Bearer token (ES256 JWT)
1. Kasutaja registreerub → saab `x-api-key` vastuspäises
2. API võti räsistatakse SHA-256 ja salvestatakse andmebaasi (mitte kunagi lihttekstina)
3. Kasutaja vahetab `userId` + `apiKey` Bearer tokeni vastu (`POST /api/v1/auth/tokens`)
4. Bearer token on ES256 allkirjastatud JWT väljadega:
   - `iss`: panga nimi
   - `aud`: `"branch-bank-api"`
   - `sub`: kasutaja ID
   - `scope`: `"user"`
   - Aegumisaeg: 3600 s (konfigureeritav)
5. Kaitstud endpoint-id kontrollivad `Authorization: Bearer <token>` päist

### 3.3 Pankadevahelised ülekanded — JWT ES256 allkirjastamine
1. Saatev pank allkirjastab ülekande ES256 JWT-ga väljadega:
   - `iss`: saatva panga ID
   - `aud`: `"branch-bank-transfer"`
   - `sub`: ülekande ID
   - `nonce`: UUID (kordusrünnakute vastu)
   - Aegumisaeg: **10 minutit**
2. Vastuvõttev pank otsib Keskpanga kataloogist saatva panga avaliku võtme
3. Allkiri kontrollitakse selle avaliku võtmega enne konto krediteerimist

### 3.4 Perioodiline sünkroniseerimine
| Toiming | Intervall | Eesmärk |
|---|---|---|
| Heartbeat Keskpangale | Iga 10 min | Panga aktiivsena hoidmine |
| Pankade nimekirja uuendus | Iga 5 min | Teiste pankade aadressid ja avalikud võtmed |
| Valuutakursside uuendus | Iga 5 min | Ajakohased kursid pankadevahlisteks ülekanneteks |

Kui Keskpank pole kättesaadav, kasutatakse andmebaasi vahemälust eelmist teadaolevat olekut.

### 3.5 Swagger UI
- Saadaval: `http://<PANGA_AADRESS>/docs`
- Turvasskeem: `BearerAuth` (HTTP Bearer, JWT formaat)
- Kõik endpoint-id on dokumenteeritud skeemide, siltide ja kirjeldustega otse koodis

---

## 4. Turvalisuse reeglid

### 4.1 Bearer tokeni kasutamine
Bearer tokenit nõutakse kõigilt endpoint-idelt, mis puudutavad kasutaja isiklikke andmeid:
- konto loomine ja vaatamine
- sissemaksed
- ülekannete algatamine ja ajaloo vaatamine
- kasutaja profiili lugemine

Tokenita päringud nendele endpoint-idele saavad vastuse `401 Unauthorized`.

### 4.2 Kasutaja kontoga seotud endpoint-ide kaitse
Lisaks tokenile kontrollitakse **omandiõigust**: JWT-st loetud `sub` (kasutaja ID) peab vastama URL-i `:userId` parameetrile. Kui kasutaja üritab pärida teise kasutaja andmeid, tagastatakse `403 Forbidden`.

### 4.3 Pankadevaheliste ülekannete allkirjastamine
Iga pankadevaheline ülekanne allkirjastatakse saatva panga **EC P-256 privaatvõtmega** (ES256 JWT). Vastuvõttev pank:
1. Võtab JWT päisest `sourceBankId`
2. Otsib Keskpanga kataloogist vastava panga avaliku võtme
3. Kontrollib JWT allkirja, `audience`, aegumisaega ja `nonce` unikaalsust

### 4.4 Privaatvõtme hoidmine
EC võtmepaar genereeritakse rakenduse **esimesel käivitusel** ja salvestatakse failidena:
- `{KEY_DIR}/bank-private.pem` — PKCS8 PEM formaat (jääb serverisse, ei jagata)
- `{KEY_DIR}/bank-public.pem` — SPKI PEM formaat (registreeritakse Keskpangas, jagatakse teistele pankadele)

Privaatvõti ei lahku kunagi serverist ning ei salvestata andmebaasi.

### 4.5 Andmed, mida ei tohi logida
- Kasutaja lihttekstne API võti (ainult räsi salvestatakse)
- Bearer tokenid
- Privaatvõti või sellega allkirjastatud andmed

### 4.6 Topeltülekannete vältimine
Sissetuleva pankadevahelise ülekande vastuvõtmisel kontrollitakse, kas sama `transferId` on juba andmebaasis olemas. Korduv päring sama ID-ga tagastab idempotentselt eduka vastuse ilma topeltkrediteerimiseta.

JWT-des kasutatav `nonce` (UUID) ning 10-minutiline aegumisaeg piiravad kordusrünnakute (replay attack) võimalust.

### 4.7 HTTP staatuskoodid vigade korral

| Kood | Kasutusjuht |
|---|---|
| `400 Bad Request` | Vigane sisend (Zod valideerimise viga) |
| `401 Unauthorized` | Puuduv või kehtetu Bearer token |
| `403 Forbidden` | Õige token, kuid ligipääs teise kasutaja ressursile |
| `404 Not Found` | Konto, kasutaja või ülekanne ei leitud |
| `409 Conflict` | Topeltülekanne (sama transferId) |
| `422 Unprocessable Entity` | Ebapiisav saldo |
| `503 Service Unavailable` | Pank pole Keskpangas registreeritud |

---

## 5. Integratsiooniskeemid

### 5.1 Kasutaja autentimise voog

```
Kasutaja/klient          Harukontori API             SQLite andmebaas
     |                        |                              |
     |-- POST /api/v1/users -->|                              |
     |                        |-- INSERT users ------------->|
     |<-- 201 + x-api-key ----|                              |
     |                        |                              |
     |-- POST /api/v1/auth/tokens (userId + apiKey) -------->|
     |                        |-- SELECT api_key_hash ------>|
     |                        |<-- räsi vastab --------------|
     |<-- 200 + Bearer JWT ----|                              |
     |                        |                              |
     |-- GET /api/v1/users/:id (Bearer) ---------------------->
     |<-- 200 kasutaja andmed --------------------------------|
```

### 5.2 Pankadevaheline ülekanne

```
Saatja klient    Harukontori A (meie)      Harukontori B         Keskpank
     |                   |                      |                    |
     |-- POST /transfers->|                      |                    |
     |  (Bearer token)    |                      |                    |
     |                    |-- GET /accounts/:nr->|                    |
     |                    |<-- konto olemas ------|                    |
     |                    |                      |                    |
     |                    | (debit A konto)       |                    |
     |                    | (sign JWT ES256)      |                    |
     |                    |-- POST /transfers/receive (JWT) -------->|
     |                    |                      | (verify sig)       |
     |                    |                      | (credit B konto)   |
     |                    |<-- 200 OK ------------|                    |
     |<-- 200 completed --|                      |                    |
```

### 5.3 Liideste kokkuvõte

| Liides | Teine süsteem | Meetod | Autentimine | Eesmärk |
|---|---|---|---|---|
| `POST /api/v1/users` | API klient | REST/JSON | Puudub | Kasutaja registreerimine |
| `POST /api/v1/auth/tokens` | API klient | REST/JSON | API võti | Bearer tokeni hankimine |
| `POST /api/v1/users/:id/accounts` | API klient | REST/JSON | Bearer JWT | Konto loomine |
| `GET /api/v1/accounts/:nr` | Teine harukontor | REST/JSON | Puudub | Konto olemasolu kontroll |
| `POST /api/v1/transfers` | API klient | REST/JSON | Bearer JWT | Ülekande algatamine |
| `POST /api/v1/transfers/receive` | Teine harukontor | REST/JSON | JWT ES256 | Sissetuleva ülekande vastuvõtmine |
| `POST /banks` | Keskpank | REST/JSON | — | Harukontori registreerimine |
| `POST /banks/{id}/heartbeat` | Keskpank | REST/JSON | — | Perioodiline elumärk |
| `GET /banks` | Keskpank | REST/JSON | — | Pankade nimekirja värskendus |
| `GET /exchange-rates` | Keskpank | REST/JSON | — | Valuutakursside värskendus |
| `/docs` | Arendaja / testklient | Swagger UI | Bearer JWT (UI kaudu) | API interaktiivne dokumentatsioon |
