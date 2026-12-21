# Sistem za upravljanje energije v pametnem domu

**Skupina 4 – *CloudForge*:** Gašper Suhadolnik, Gašper Harej
<!-- CloudForge — Built in Code. Forged in the Cloud. -->

## Opis projekta

Aplikacija uporabnikom pametnega doma omogoča pregled nad porabo energije in energetsko učinkovito upravljanje naprav. Uporabnik lahko naprave ročno vklaplja in izklaplja, nastavi urnike za samodejni vklop in izklop, spremlja porabo in druge meritve na grafih in zahteva nasvet, kako porabo zmanjšati. Nasvet pripravi zunanji jezikovni model (LLM) na podlagi dejanskih meritev in nastavljenih urnikov.

Rešitev je zasnovana kot cloud-native aplikacija s štirimi mikrostoritvami in spletnim vmesnikom, nameščena na Kubernetes v oblaku Microsoft Azure.

## Kako sistem deluje – primer z enim grelnikom

1. **Od klika do grafa.** Uporabnik v vmesniku vklopi grelnik. Angular pošlje ukaz v `device-service`, ki začne (prek simulatorja) ustvarjati meritve moči in jih objavlja na NATS JetStream. `telemetry-service` meritve prebere in shrani v svojo bazo. Ko uporabnik v vmesniku odpre grelnik, vmesnik prek REST dobi podatke za graf, na strani *Poraba* pa vidi porabo v kWh.
2. **Samodejni izklop.** Uporabnik nastavi izklop ob 7.30. `automation-service` shrani pravilo in ob predvideni uri prek gRPC pokliče `device-service`, ki grelnik izklopi brez uporabnikovega klika.
3. **Priporočilo.** Uporabnik klikne *Predlagaj prihranek*. `insights-service` prek gRPC pridobi povzetek porabe iz `telemetry-service`, prek GraphQL aktivna pravila iz `automation-service`, prek REST pa imena naprav iz `device-service`. Skupaj s cenami elektrike to pošlje zunanjemu LLM API-ju in uporabniku vrne predloge. Uporabnik se sam odloči, ali bo urnik prilagodil. Podrobnosti so v [nasvet.md](docs/nasvet.md).

Če LLM ali `telemetry-service` nista dosegljiva, ročno upravljanje in urniki še vedno delujejo, vmesnik pa prikaže obvestilo, da priporočilo trenutno ni na voljo.

## Shema arhitekture

![Shema arhitekture](images/arhitektura.svg "Shema arhitekture")

| Povezava | Način | Namen |
| --- | --- | --- |
| UI → vse mikrostoritve | REST (prek Gateway API) | upravljanje naprav, grafi meritev, urniki, priporočila |
| device-service → telemetry-service | NATS JetStream (CloudEvents) | meritve in spremembe stanja naprav ([pogodbe.md](docs/pogodbe.md), [asyncapi.yaml](docs/asyncapi.yaml)) |
| automation-service → device-service | gRPC | vklop ali izklop naprave po urniku |
| insights-service → telemetry-service | gRPC | povzetek meritev za priporočilo ([telemetry.proto](docs/proto/telemetry.proto)) |
| insights-service → automation-service | GraphQL | poizvedba po aktivnih pravilih |
| insights-service → device-service | REST | imena naprav za priporočilo |
| insights-service → LLM API | HTTPS z API ključem | priprava priporočila |
| Home Assistant / Raspberry Pi → device-service | REST webhook | *neobvezno:* resnični senzor (npr. odprto okno) |

## Mikrostoritve in podatki

| Mikrostoritev | Odgovornost | Podatkovna baza | Skrbnik |
| --- | --- | --- | --- |
| `device-service` | dodajanje, odstranjevanje, vklop in izklop naprav; trenutno stanje; simulator naprav | PostgreSQL – naprave in stanja | Suhadolnik |
| `telemetry-service` | prejemanje meritev in sprememb stanja iz NATS, shranjevanje, podatki za grafe, povzetek meritev | PostgreSQL – meritve in stanja | Harej |
| `automation-service` | urniki in pravila (dodajanje, brisanje, vklop/izklop pravila), izvajanje ob uri, GraphQL API | PostgreSQL – pravila | Suhadolnik |
| `insights-service` | sestavljanje konteksta in klic LLM API-ja; odpornost na izpade | brez baze (priporočilo se sestavi ob zahtevi) | Harej |
| Angular UI | strani *Naprave*, *Poraba*, *Urniki*, priporočilo | – | Suhadolnik |

Nobena mikrostoritev ne dostopa neposredno do baze druge mikrostoritve; podatke drugih storitev dobi le prek njihovih API-jev ali dogodkov.

Vsaka storitev ima svoj repozitorij `home-energy-<ime>` (npr. `home-energy-ui`, `home-energy-devices`, `home-energy-telemetry`). Skupna infrastruktura (NATS) je v [`home-energy-infra`](https://github.com/rso-project-team04/home-energy-infra).

## Primeri uporabe

| # | Ime | Opis | Udeležene mikrostoritve |
| - | --- | --- | --- |
| 1 | Dodajanje nove naprave | Uporabnik doda novo napravo v sistem. | device-service |
| 2 | Ročno upravljanje naprave | Uporabnik vklopi ali izklopi napravo; pri tem vidi njeno trenutno stanje in grafe njenih meritev. | device-service, telemetry-service |
| 3 | Nastavitev urnika | Uporabnik ustvari pravilo za samodejni vklop ali izklop naprave. | automation-service, device-service |
| 4 | Pregled porabe | Uporabnik izbere obdobje (dan, teden, mesec) in vidi porabo doma v kWh, razdelitev po vrstah naprav in oceno stroškov. | telemetry-service, device-service |
| 5 | Predlogi za zmanjšanje porabe | Uporabnik zahteva nasvet; sistem združi povzetek meritev in aktivna pravila ter ju pošlje LLM-u, ki vrne predlog. | insights-service, telemetry-service, automation-service, device-service |

## Tehnologije

| Področje | Tehnologija |
| --- | --- |
| Spletni vmesnik | Angular |
| Mikrostoritve | FastAPI, Spring Boot |
| Podatkovne baze | PostgreSQL (ločena baza za vsako storitev) |
| Asinhrona komunikacija | NATS JetStream, dogodki v obliki CloudEvents, pogodba v AsyncAPI |
| Sinhrona komunikacija | REST, gRPC, GraphQL |
| Vstopna točka | Kubernetes Gateway API (Envoy Gateway) |
| Identiteta (neobvezno) | Keycloak (OIDC) |
| Zunanji API | LLM API |
| Vsebniki in orkestracija | Docker, Kubernetes |
| Oblak | Microsoft Azure – AKS, Azure Container Registry |
| Namestitev | Helm (okolja `dev` – lokalno, `staging` in `prod` – Azure), GitHub Actions |

## Izbrane zahteve

| # | Zahteva | Točke |
| - | --- | --- |
| 1 | Repozitorij | 2 |
| 2 | Mikrostoritve in cloud-native aplikacija | 5 |
| 3 | Podatkovna baza za vsako mikrostoritev | 3 |
| 4 | Dokumentacija | 3 |
| 5 | Dokumentacija API | 4 |
| 6 | Cevovod CI/CD | 6 |
| 7 | Helm charts | 5 |
| 8 | Namestitev v oblak (Azure) | 6 |
| 9 | Zunanji API (LLM) | 4 |
| 11 | Preverjanje zdravja | 5 |
| 13 | Izolacija in toleranca napak | 6 |
| 14 | Upravljanje s konfiguracijo | 5 |
| 15 | Grafični vmesnik | 5 |
| 17 | GraphQL in gRPC | 5 |
| 18 | Event streaming (NATS JetStream) | 6 |
| | **Skupaj** | **70** |

Vse obvezne zahteve (1, 2, 3, 4, 8, 15) so vključene. Kot rezervo načrtujemo še zahtevo 20 (zbiranje metrik) in po možnosti 19 (centralizirano beleženje dnevnikov) ter dodatno zahtevo 22 (Terraform).

## Veje in način dela

- `main` – stabilna različica; vsaka sprememba v `main` se samodejno testira in namesti v okolje `staging`, v `prod` pa po ročni potrditvi.
- `dev` – skupna razvojna veja; ob vsaki spremembi se poženejo testi.
- `feature/<opis>` – en zaključen kos dela, narejen iz `dev`.

Ko je kos dela končan in testi gredo skozi, avtor odpre *pull request* v `dev` in kot pregledovalca doda drugega. V opisu na kratko napiše, kaj je naredil in kako je preizkusil. Ko drugi odobri, PR združi avtor (*Create a merge commit*). Ob koncu vsake faze se `dev` združi v `main`.

Če se spremeni pogodba med storitvami, gre sprememba najprej v ta repozitorij, šele nato v kodo.

Okolja: `dev` teče lokalno v kind, `staging` in `prod` pa v gruči AKS, vsako v svojem imenskem prostoru z lastnim NATS-om.

## Namestitev in zagon

Navodila za lokalni zagon in namestitev s Helmom so v README-ju posameznega repozitorija. Najprej v gruči postavite NATS iz [`home-energy-infra`](https://github.com/rso-project-team04/home-energy-infra), nato storitve.

## Razvojni načrt

Faze razvoja, delitev dela in merila, kdaj je posamezna faza končana: [docs/razvojni-nacrt.md](docs/razvojni-nacrt.md).
