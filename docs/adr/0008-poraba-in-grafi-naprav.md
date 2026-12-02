# ADR-0008: Stran Poraba in grafi naprav

Status: sprejeto (2026-12-03)

## Kontekst
Stran *Poraba* v vmesniku kaže porabo doma v kWh, razdelitev po vrstah naprav in oceno stroškov. Naprave pa imajo tudi druge meritve (temperatura, vlaga, okno) in stanja.

## Odločitev
- *Poraba*: poraba v kWh za vse naprave (`GET /api/telemetry/energy`). Seštevek in razdelitev po vrstah naredi vmesnik s seznamom naprav iz device-service, ceno pa s tarifo iz svoje konfiguracije.
- *Naprave*: ob izbrani napravi grafi vseh njenih meritev in stanj (`/metrics/{metric}`, `/state/{attribute}`).

## Posledice
+ telemetry-service ne potrebuje podatka o vrsti naprave
+ porabo izračuna iz meritev moči, ločena metrika za energijo ni potrebna
- vmesnik za *Porabo* kliče dve storitvi
