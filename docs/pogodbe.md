# Pogodbe med storitvami

Tu je zapisano, kakšna sporočila si storitve pošiljajo prek NATS JetStream in katere klice REST uporablja vmesnik za grafe in porabo. Strojno berljiva pogodba za dogodke je v [asyncapi.yaml](asyncapi.yaml), za gRPC v [proto/telemetry.proto](proto/telemetry.proto), za REST pa v OpenAPI vsake storitve.

Če kaj spreminjamo, najprej popravimo ta dokument in `asyncapi.yaml` (PR), šele nato kodo. Dodajamo, ne spreminjamo: novo polje, metrika ali lastnost ne potrebuje nove verzije. Če kaj preimenujemo, odstranimo ali spremenimo tip, dobi dogodek novo verzijo (`.v1` → `.v2`) in nekaj časa objavljamo obe.

## Meritve in stanja

Imamo dve vrsti dogodkov:

- **meritev** – nekaj, kar naprava samo izmeri: moč, temperatura, vlaga, ali je okno odprto
- **sprememba stanja** – nekaj, kar lahko nastavimo: vklop/izklop. Pri tem vedno zapišemo, kdo je spremembo sprožil.

Če dodajamo novo vrednost: če jo lahko nastaviš z ukazom, je stanje, drugače je meritev.

Oboje objavlja samo device-service. Ukazi (vklopi, izklopi) ne gredo prek NATS, ampak neposredno v device-service (REST iz vmesnika, gRPC iz automation-service).

## Oblika: CloudEvents

Vsak dogodek je [CloudEvent 1.0](https://cloudevents.io) v JSON obliki.

| polje | vsebina |
| --- | --- |
| `specversion` | `"1.0"` |
| `type` | ime dogodka v pretekliku z verzijo, npr. `si.rso.homeenergy.MeritevIzmerjena.v1` |
| `source` | `/device-service` |
| `id` | UUID, ki ga ustvari pošiljatelj; isti gre v glavo `Nats-Msg-Id`, da JetStream zavrže dvojnike |
| `time` | kdaj je bilo izmerjeno oziroma kdaj se je stanje spremenilo (ne čas pošiljanja), UTC, npr. `2026-12-01T18:00:00Z` |
| `subject` | `deviceId` |
| `datacontenttype` | `application/json` |
| `data` | vsebina dogodka (spodaj) |

`deviceId` sme vsebovati samo `a-z`, `0-9`, `_` in `-` (do 64 znakov). Pika ni dovoljena, ker bi pokvarila NATS subject. device-service to preveri, ko se naprava ustvari, in vrne `400`.

`subject`, metrika oziroma lastnost v NATS subjectu se morajo ujemati s tistimi v dogodku.

### Objava brez izgube

device-service spremembo in dogodek zapiše v isti transakciji, dogodek v tabelo `outbox`. Ločena zanka bere neposlane vrstice (`FOR UPDATE SKIP LOCKED`), jih objavi z JetStream publish in glavo `Nats-Msg-Id` ter jih označi kot poslane. Če objava ne uspe, jo ponovi z istim `id`. Tako se dogodek ne izgubi, tudi če se storitev sesuje takoj po zapisu v bazo. Poslane vrstice se občasno pobrišejo.

Isti dogodek lahko pride dvakrat, zato ga prejemnik shrani samo enkrat (`UNIQUE` na `id`).

## Meritev

NATS subject: `telemetry.<deviceId>.<metric>`

```json
{
  "specversion": "1.0",
  "type": "si.rso.homeenergy.MeritevIzmerjena.v1",
  "source": "/device-service",
  "id": "6f1c2a9e-3b7d-4c51-9a0e-2d8f4b7c1e05",
  "time": "2026-12-01T18:00:00Z",
  "subject": "grelnik-1",
  "datacontenttype": "application/json",
  "data": { "metric": "power", "value": 1850, "unit": "W" }
}
```

`data`:
- `metric` – ime metrike, male črke, številke in `_`
- `value` – število ali `true`/`false`
- `unit` – enota, pri da/ne vrednostih `null`

Metrike, ki jih trenutno pošiljamo:

| metric | value | unit |
| --- | --- | --- |
| `power` | število ≥ 0 | `W` |
| `temperature` | število | `°C` |
| `humidity` | število 0–100 | `%` |
| `contact` | `true` = odprto, `false` = zaprto | `null` |

telemetry-service tega seznama ne preverja. Sprejme vsako metriko s pravilno obliko, zato nova metrika pomeni spremembo samo v device-service.

Vsaka meritev se pošlje takoj, ko se vrednost spremeni, in vsaj vsako minuto, tudi če se ni spremenila. Tudi izklopljena naprava pošilja `power` (takrat `0`).

## Sprememba stanja

NATS subject: `device.<deviceId>.state.<attribute>`

```json
{
  "specversion": "1.0",
  "type": "si.rso.homeenergy.StanjeNapraveSpremenjeno.v1",
  "source": "/device-service",
  "id": "b2d4f6a8-1c3e-4a5b-9d7f-2e4c6a8b0d1f",
  "time": "2026-12-02T07:30:00Z",
  "subject": "grelnik-1",
  "datacontenttype": "application/json",
  "data": { "attribute": "on", "value": false, "unit": null, "trigger": "automation" }
}
```

`data`:
- `attribute` – ime lastnosti, male črke, številke in `_`
- `value` – nova vrednost, število ali `true`/`false`
- `unit` – enota, pri da/ne vrednostih `null`
- `trigger` – kdo je sprožil spremembo:
  - `user` – uporabnik v aplikaciji
  - `automation` – urnik iz automation-service
  - `device` – nekdo je pritisnil gumb na sami napravi

Lastnosti, ki jih trenutno pošiljamo:

| attribute | value | unit |
| --- | --- | --- |
| `on` | `true` / `false` | `null` |

Za vsako spremenjeno lastnost gre svoj dogodek. Če se nič ne spremeni, ni dogodka.

## Streami in napake pri obdelavi

Streame ustvari [`home-energy-infra`](https://github.com/rso-project-team04/home-energy-infra).

| stream | subjecti | hrani |
| --- | --- | --- |
| `TELEMETRY` | `telemetry.>` | 7 dni ali 512 MB |
| `DEVICE_EVENTS` | `device.>` | 30 dni ali 128 MB |
| `DLQ` | `dlq.>` | 30 dni ali 128 MB |

Če prejemnik sporočila ne more obdelati:

- **neveljavno sporočilo** (napačna oblika, subject se ne ujema z vsebino): objavi ga na `dlq.<storitev>`, npr. `dlq.telemetry`, z razlogom v glavi `Error`, in ga zavrže. Tako ne ustavi ostalih sporočil, v `DLQ` pa ga lahko pregledamo in pošljemo znova.
- **začasna napaka** (npr. baza ne dela): sporočila ne potrdi, NATS ga dostavi znova z vedno daljšim zamikom, največ 1 minuto. Število poskusov ni omejeno, da se sporočilo ne izgubi, če je baza nekaj minut nedosegljiva.

## REST: telemetry-service

### Grafi ene naprave

```
GET /api/telemetry/devices/{deviceId}/metrics/{metric}?start=…&end=…&interval=…
GET /api/telemetry/devices/{deviceId}/state/{attribute}?start=…&end=…
```

- `start` in `end` sta obvezna, s časovnim pasom, npr. `2026-12-01T17:00:00Z`. Upoštevajo se meritve od `start` do `end`; `end` ni vključen.
- `interval` je `5m`, `1h` ali `1d` in se uporablja samo pri številskih meritvah. Intervali se štejejo od `start`, zato vmesnik za dnevni pogled pošlje lokalno polnoč (v UTC) in dnevi se ujemajo.
- Najdaljše obdobje je odvisno od intervala: pri `5m` 2 dni, pri `1h` 31 dni, pri `1d` 366 dni. Brez intervala (da/ne meritve in stanja) je največ 31 dni.

```json
{
  "unit": "W",
  "points": [
    { "t": "2026-12-01T17:00:00Z", "value": 0 },
    { "t": "2026-12-01T18:00:00Z", "value": 1850 }
  ]
}
```

| kaj | kaj je v `points` | kako se riše |
| --- | --- | --- |
| številska meritev (`power`, `temperature`, `humidity`) | povprečje za vsak interval, `t` je začetek intervala; intervala brez meritev ni | črta |
| da/ne meritev (`contact`) in vsa stanja (`on`) | vse spremembe v obdobju; prva točka je stanje ob `start`, če je znano | stopnice; zadnja vrednost velja do `end` |

Točke so urejene po času. `unit` je enota iz dogodkov.

### Poraba

```
GET /api/telemetry/energy?start=…&end=…&interval=1h|1d
```

Poraba v kWh za vse naprave, ki pošiljajo `power`. telemetry-service jo izračuna iz meritev moči, zato ločena metrika za energijo ni potrebna. Za `start`, `end` in `interval` veljajo ista pravila kot pri grafih.

Vsaka meritev moči velja do naslednje meritve iste naprave, a največ 2 minuti. Če device-service moči ne pošilja vsaj vsako minuto, se poraba za čas brez meritev ne šteje. Če meritev velja čez mejo intervala, se poraba razdeli med oba intervala.

```json
{
  "unit": "kWh",
  "devices": [
    {
      "deviceId": "grelnik-1",
      "points": [
        { "t": "2026-12-01T00:00:00Z", "value": 12.4 },
        { "t": "2026-12-02T00:00:00Z", "value": 9.8 }
      ]
    }
  ]
}
```

Stran *Poraba* iz tega sešteje porabo doma, razdelitev po vrstah naprav pa naredi s seznamom naprav iz device-service, ceno pa s tarifo iz svoje konfiguracije. telemetry-service ne ve, katere vrste so naprave.

### Napake

- naprava ali obdobje brez podatkov → `200` s prazno `points` oziroma `devices`
- napačni parametri → `400`

Napake so v obliki Problem Details ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)), `Content-Type: application/problem+json`:

```json
{ "type": "about:blank", "title": "Bad Request", "status": 400, "detail": "interval must be 5m, 1h or 1d" }
```

## gRPC: telemetry-service

`insights-service` z metodo `GetUsageSummary` dobi povzetek porabe, ki ga potrebuje za nasvet ([nasvet.md](nasvet.md)). Oblika sporočil je v [proto/telemetry.proto](proto/telemetry.proto).

- `start` je vključen, `end` ni. `start` mora biti polna ura, obdobje je dolgo največ 31 dni.
- `time_zone` je ime časovnega pasu, npr. `Europe/Ljubljana`. Po njem se določi ura dneva ter ali je delavnik ali vikend. Praznikov ne ločimo.
- Poraba se računa enako kot pri REST `/energy`.
- Odjemalec čaka na odgovor največ 5 s.

| status | kdaj |
| --- | --- |
| `OK` s praznim seznamom | v obdobju ni podatkov |
| `INVALID_ARGUMENT` | napačni parametri |
| `UNAVAILABLE`, `DEADLINE_EXCEEDED` | storitev ali baza trenutno ne dela; klic se sme ponoviti |

## Pravila za vse klice med storitvami

- pogodba je v repozitoriju: OpenAPI za REST, `.proto` za gRPC, SDL za GraphQL, AsyncAPI za dogodke
- vsak klic ima časovno omejitev
- napake REST so Problem Details, napake gRPC so statusi gRPC
- `POST`, ki nekaj spremeni, sprejme glavo `Idempotency-Key`
- gRPC v Kubernetes gre prek headless Service
- GraphQL ima omejeno globino poizvedb
