# ADR-0001: NATS JetStream za dogodke

Status: sprejeto (2026-12-03)

## Kontekst
device-service mora meritve in spremembe stanja pošiljati drugim storitvam asinhrono (zahteva 18). Prva shema je imela Kafko. Promet je majhen (nekaj naprav, meritev na nekaj sekund), gruča pa teče na kreditu Azure for Students.

## Odločitev
Uporabimo NATS z JetStreamom. Meritve gredo v stream `TELEMETRY`, spremembe stanja v `DEVICE_EVENTS`.

## Posledice
+ en majhen strežnik, namestitev z uradnim Helm chartom
+ trajnost, izrecna potrditev, ponovna dostava in deduplikacija (`Nats-Msg-Id`) so vgrajeni
- manj orodij kot pri Kafki (ni Kafka Connect in Debeziuma), zato outbox z anketiranjem (ADR-0004)
- ni particij; več porabnikov si deli delo prek istega consumerja
