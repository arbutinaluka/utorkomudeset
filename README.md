# utorkomudeset
Web aplikacija za upravljanje Studentskom futsal ligom „Utorkom u 10“.

Repozitorij je organiziran kao monorepo. Frontend i backend razvijaju se
u zasebnim direktorijima unutar istog Git repozitorija.

## Struktura repozitorija

| Putanja | Namjena |
| --- | --- |
| `frontend/` | Izvorni kod i konfiguracija frontend aplikacije. |
| `backend/` | Izvorni kod i konfiguracija backend aplikacije. |
| `.gitignore` | Zajednička pravila za datoteke koje Git treba ignorirati. |

## Trenutačno stanje

Direktoriji `frontend/` i `backend/` pripremljeni su za početak razvoja.
Svaki tim u svoj direktorij dodaje projekt i upute za instalaciju ovisnosti,
lokalno pokretanje i testiranje. Datoteka `.gitkeep` može se ukloniti kad se
u pripadajući direktorij dodaju prve datoteke projekta.

## Rad s granama

- `main` sadrži stabilne verzije projekta.
- `develop` je grana na kojoj se objedinjuju promjene tijekom razvoja.
- `feature/*` grane kreiraju se iz aktualne grane `develop`. Primjeri su
  `feature/backend-setup` i `feature/frontend-setup`.

Kad je promjena spremna, otvara se pull request prema `develop`. U opisu
navedi što je promijenjeno i kako je promjena provjerena. Ako jedna
funkcionalnost zahtijeva promjene u frontendu i backendu, obje mogu biti
u istom pull requestu.

## Lokalne postavke

Lokalne `.env` datoteke ignorira Git. Ako aplikacija zahtijeva varijable
okruženja, u odgovarajući direktorij dodaje se `.env.example` s nazivima
varijabli i oglednim vrijednostima bez lozinki ili API ključeva.
