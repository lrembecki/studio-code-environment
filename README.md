# studio-code-environment

Self-hosted Coder na VPS z:
- Coder + PostgreSQL (tylko siec wewnetrzna)
- Caddy jako reverse proxy z automatycznym TLS
- Sekretami trzymanymi poza repo w `.env`

## Struktura

```
studio-code-environment/
|- docker-compose.yml
|- Caddyfile
|- .env.example
|- .gitignore
`- README.md
```

## Wymagania

- VPS z Linuxem i publicznym IP
- DNS: rekord `A`/`AAAA` dla `CODER_DOMAIN` wskazuje na VPS
- Zainstalowane Docker + Docker Compose plugin
- Otwarte porty `80/tcp` i `443/tcp`

## Uruchomienie krok po kroku

1. Wejdz do katalogu projektu:
   ```bash
   cd studio-code-environment
   ```
2. Utworz lokalny plik sekretow:
   ```bash
   cp .env.example .env
   ```
3. Uzupelnij `.env` prawdziwymi wartosciami (zwlaszcza `POSTGRES_PASSWORD`, `CODER_DOMAIN`, `ACME_EMAIL`).
4. Uruchom stack:
   ```bash
   docker compose up -d
   ```
5. Sprawdz logi podczas pierwszego startu (wydanie certyfikatu TLS):
   ```bash
   docker compose logs -f caddy coder postgres
   ```
6. Wejdz na:
   ```text
   https://<CODER_DOMAIN>
   ```

## Operacje

- Zatrzymanie:
  ```bash
  docker compose down
  ```
- Aktualizacja obrazow i restart:
  ```bash
  docker compose pull
  docker compose up -d
  ```

## Bezpieczenstwo

- `.env` jest ignorowany przez Git i nie powinien trafic do repozytorium.
- PostgreSQL nie wystawia portu na hosta i dziala tylko w sieci wewnetrznej `coder_internal`.
- TLS obsluguje Caddy i odnawia certyfikaty automatycznie.
