# Pogodbe med storitvami

Tu je zapisano, kakšna sporočila si storitve pošiljajo prek NATS JetStream in kako vmesnik dobi podatke za grafe. Če kaj spreminjamo, najprej popravimo ta dokument (PR), potem kodo. Pri novi metriki ali lastnosti najprej posodobimo storitev, ki bere, šele nato device-service, sicer bralec nova sporočila zavrže. Če kaj preimenujemo ali odstranimo, povečamo `schemaVersion`.

## Meritve in stanja

Imamo dve vrsti sporočil:

- **meritev** – nekaj, kar naprava samo izmeri: moč, temperatura, vlaga, ali je okno odprto
- **sprememba stanja** – nekaj, kar lahko nastavimo: vklop/izklop, svetlost. Pri tem vedno zapišemo, kdo je spremembo sprožil.

Če dodajamo novo vrednost: če jo lahko nastaviš z ukazom, je stanje, drugače je meritev.

Oboje objavlja samo device-service.

## Splošno

- JSON, imena polj v camelCase
- `schemaVersion` je zaenkrat `1`
- `eventId` je UUID, ki ga ustvari pošiljatelj. Isti ID gre tudi v glavo `Nats-Msg-Id`, da JetStream zavrže dvojnike.
- čas je v UTC, npr. `2026-12-01T18:00:00Z`
- `deviceId` sme vsebovati samo `a-z`, `0-9`, `_` in `-` (do 64 znakov). Pika ni dovoljena, ker bi pokvarila subject. device-service to preveri, ko se naprava ustvari, in vrne `400`.
- `deviceId` in ime metrike/lastnosti v subjectu se morata ujemati s tistim v JSON-u
- objavljamo z JetStream publish (počaka, da stream sporočilo shrani); če ne uspe, ga ponovimo z istim `eventId`

## Meritev

Subject: `telemetry.<deviceId>.<metric>`

```json
{
  "schemaVersion": 1,
  "eventId": "6f1c2a9e-3b7d-4c51-9a0e-2d8f4b7c1e05",
  "deviceId": "grelnik-1",
  "metric": "power",
  "value": 1850,
  "measuredAt": "2026-12-01T18:00:00Z"
}
```

| metric | value | enota |
| --- | --- | --- |
| `power` | število ≥ 0 | W |
| `temperature` | število | °C |
| `humidity` | število 0–100 | % |
| `contact` | `true` = odprto, `false` = zaprto | – |

Enot ne pošiljamo, veljajo te iz tabele. `measuredAt` je čas meritve, ne čas pošiljanja.

Vsaka meritev se pošlje takoj, ko se vrednost spremeni, in vsaj vsako minuto, tudi če se ni spremenila. Tako so v grafu podatki za vsak interval. Simuliran grelnik pošilja `power` vsakih 5 s, tudi ko je izklopljen (takrat `0`).

## Sprememba stanja

Subject: `device.<deviceId>.state.<attribute>`

```json
{
  "schemaVersion": 1,
  "eventId": "b2d4f6a8-1c3e-4a5b-9d7f-2e4c6a8b0d1f",
  "deviceId": "grelnik-1",
  "attribute": "on",
  "value": false,
  "trigger": "automation",
  "occurredAt": "2026-12-02T07:30:00Z"
}
```

| attribute | value |
| --- | --- |
| `on` | `true` / `false` |
| `brightness` | celo število 0–100 (%) |

`trigger` je lahko:
- `user` – uporabnik v aplikaciji
- `automation` – urnik iz automation-service
- `device` – nekdo je pritisnil gumb na sami napravi

device-service pošlje dogodek šele, ko je sprememba izvedena in shranjena v njegovi bazi. Za vsako spremenjeno lastnost gre svoj dogodek (luč vklopljena na 70 % = dva dogodka). Če se nič ne spremeni, ni dogodka.

## REST za grafe (telemetry-service)

```
GET /api/telemetry/devices/{deviceId}/metrics/{metric}?from=…&to=…&interval=…
GET /api/telemetry/devices/{deviceId}/state/{attribute}?from=…&to=…
```

- `from` in `to` sta obvezna, v UTC. Obdobje je lahko dolgo največ 31 dni.
- `interval` je `5m`, `1h` ali `1d` in se uporablja samo pri `power`, `temperature` in `humidity`. Intervali se štejejo od `from`, zato vmesnik za dnevni pogled pošlje lokalno polnoč (v UTC) in dnevi se ujemajo.

Odgovor:

```json
{
  "unit": "W",
  "points": [
    { "t": "2026-12-01T17:00:00Z", "value": 0 },
    { "t": "2026-12-01T18:00:00Z", "value": 1850 }
  ]
}
```

| vrednosti | kaj je v `points` | kako se riše |
| --- | --- | --- |
| `power`, `temperature`, `humidity` | povprečje za vsak interval, `t` je začetek intervala; intervala brez meritev ni | črta |
| `contact`, `on`, `brightness` | vse spremembe v obdobju; prva točka je stanje ob `from`, če je znano | stopnice; zadnja vrednost velja do `to` |

Točke so urejene po času. `unit` je enota iz zgornjih tabel, pri da/ne vrednostih je `null`.

Primer za okno:

```json
{
  "unit": null,
  "points": [
    { "t": "2026-12-01T00:00:00Z", "value": false },
    { "t": "2026-12-01T18:02:11Z", "value": true },
    { "t": "2026-12-01T18:20:40Z", "value": false }
  ]
}
```

Napake:
- naprava brez podatkov → `200` s prazno `points` (telemetry-service ne ve, katere naprave obstajajo)
- neznana metrika ali lastnost, `from` za `to`, obdobje daljše od 31 dni, manjkajoč ali napačen `interval` → `400`
