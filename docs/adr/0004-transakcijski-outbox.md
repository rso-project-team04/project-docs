# ADR-0004: Transakcijski outbox v device-service

Status: sprejeto (2026-12-03)

## Kontekst
device-service ob spremembi zapiše stanje v svojo bazo in objavi dogodek. Če se sesuje med obema korakoma, je sprememba v bazi, dogodka pa ni (problem dvojnega pisanja). Porazdeljena transakcija med bazo in NATS ni mogoča.

## Odločitev
Sprememba in dogodek se zapišeta v isti transakciji; dogodek v tabelo `outbox (id, subject, vsebina, ustvarjen, poslan)`. Ločena zanka v device-service bere neposlane vrstice (`FOR UPDATE SKIP LOCKED`), jih objavi z JetStream publish in glavo `Nats-Msg-Id = id` ter jih označi kot poslane.

Na strani prejemnika je `UNIQUE` na ID dogodka (inbox), ker lahko isti dogodek pride dvakrat.

## Posledice
+ dogodek se ne izgubi
+ ponovna objava je varna, ker JetStream zavrže dvojnike
- dogodek pride z zamikom do enega intervala anketiranja
- poslane vrstice je treba občasno brisati
