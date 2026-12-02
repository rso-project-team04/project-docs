# ADR-0003: CloudEvents in AsyncAPI

Status: sprejeto (2026-12-03)

## Kontekst
Pogodba za dogodke mora biti v repozitoriju in strojno preverljiva. Dogodki morajo imeti ime v pretekliku, verzijo in shemo.

## Odločitev
Vsak dogodek je CloudEvent 1.0 s tipom `si.rso.energija.<Ime>.v1`. Shema je v `docs/asyncapi.yaml` (AsyncAPI 3.0), razlaga v `docs/pogodbe.md`. Dogodek nosi tudi enoto, zato telemetry-service ne potrebuje seznama dovoljenih metrik.

## Posledice
+ standardna ovojnica (`id`, `time`, `source`, `subject`), ki jo poznajo orodja
+ verzija je v tipu; prelomna sprememba pomeni `.v2`, dodajanje ne
+ nova metrika pomeni spremembo samo v device-service
- sporočila so nekoliko daljša
