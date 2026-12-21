# Razvojni načrt

Ta dokument je za naju: kaj lahko vsak začne sam, kje se najino delo poveže in kako preveriva, da stvar deluje. Opis sistema je v [README](../README.md).

Načrt je razdeljen na faze, ne na tedne. Ko je skupni preizkus faze uspešen, takoj nadaljujeva z naslednjo.

## Delitev dela

| | Harej | Suhadolnik |
| --- | --- | --- |
| Mikrostoritve | `telemetry-service`, `insights-service` | `device-service`, `automation-service` |
| Infrastruktura | NATS JetStream, Azure (AKS, ACR), GitHub Actions | Helm charti (`dev`, `staging`, `prod`), sonde in konfiguracija v Helmu |
| Vmesnik | – | Angular (Naprave, Poraba, Urniki, priporočilo) |

## Pogodbe

Kako si storitve pošiljajo dogodke in kaj vrača REST za grafe in porabo, je v [pogodbe.md](pogodbe.md) in [asyncapi.yaml](asyncapi.yaml). Zato lahko vsak dela sam: Suhadolnik riše grafe s testnimi podatki, Harej razvija `telemetry-service` s testnim dogodkom. Ponovno se usedeva skupaj, ko simulator pošlje prvo meritev v `telemetry-service`.

## Faze

### Faza 1 – Od klika do grafa

| Harej | Suhadolnik |
| --- | --- |
| Postavi NATS JetStream v `home-energy-infra`. `telemetry-service` sprejema dogodke, jih shrani v svojo bazo, pokvarjene pošlje v DLQ in izpostavi REST za grafe in porabo. Uredi dostop do Azure (Azure for Students) in preveri kredite. | Naredi `device-service` z napravami, simulatorjem naprav in outboxom za dogodke ter strani *Naprave* (z grafi) in *Poraba* v Angularju. Prijavo v vmesniku zaenkrat izklopi. |

**Faza je končana, ko** v brskalniku vklopiva grelnik, na njegovem grafu vidiva novo meritev, na strani *Poraba* pa porabo v kWh. README v repozitoriju s kodo ima navodila za lokalni zagon, veje `main` in `dev` pa obstajata.

**Zahteve:** #1, #15, #18 → **13 točk**

### Faza 2 – Samodejni izklop

| Harej | Suhadolnik |
| --- | --- |
| V `telemetry-service` pripravi gRPC metodo za povzetek meritev (uporabil jo bo `insights-service`). | Naredi pravila v `automation-service`, njihovo shranjevanje in klic gRPC v `device-service` za vklop/izklop. Doda stran *Urniki*. |

**Faza je končana, ko** nastaviva uro in se grelnik sam izklopi. Pokaževa tudi, da vse tri storitve s trajnimi podatki berejo in pišejo vsaka v svojo bazo.

**Zahteve:** #3 → **skupaj 16**

### Faza 3 – Priporočilo in izpad

| Harej | Suhadolnik |
| --- | --- |
| `insights-service`: klic zunanjega LLM API-ja (API ključ v Kubernetes Secret) in odpornost: časovne omejitve, omejene ponovitve (retry) in circuit breaker. | V `automation-service` izpostavi aktivna pravila prek GraphQL. V Angularju prikaže priporočilo ali obvestilo, da ni na voljo. |

**Faza je končana, ko** dobiva priporočilo na podlagi dejanskih meritev in pravil. Nato preizkusiva izpad LLM-ja in posebej ustaviva `telemetry-service`. Pokaževa, da ročni vklop in urniki še delujejo ter da se priporočila po obnovitvi vrnejo.

**Zahteve:** #9, #13, #17 → **skupaj 31**

### Faza 4 – Od spremembe kode do javne aplikacije

| Harej | Suhadolnik |
| --- | --- |
| Na **Microsoft Azure** postavi gručo **AKS** in **Azure Container Registry**. V GitHub Actions nastavi teste, gradnjo slik in namestitev: ob spremembi v `main` v `staging`, v `prod` po ročni potrditvi. | Pripravi Helm charte za okolja `dev`, `staging` in `prod` ter preveri namestitev in posodobitev s Helmom. Vsak chart doda svojo `HTTPRoute` za vstopno točko (Gateway API). Prvi chart lahko preizkusi takoj, ko obstaja slika `device-service`. |

**Faza je končana, ko** majhno spremembo združiva v `main` in jo vidiva na javno dostopni aplikaciji. Drug po najinih navodilih ponovi postopek.

**Zahteve:** #2, #4, #6, #7, #8 → **skupaj 56** (vse obvezne zahteve izpolnjene)

*Neobvezno:* infrastrukturo na Azure opiševa s Terraformom (#22, +3 dodatne točke).

### Faza 5 – Preverjanje in zagovor

| Harej | Suhadolnik |
| --- | --- |
| Za `telemetry-service` in `insights-service` dopolni dokumentacijo OpenAPI (primeri uspešnih odgovorov in napak) ter končne točke za preverjanje zdravja. Pripravi prikaz spremembe nastavitve med delovanjem. | Enako za `device-service` in `automation-service`. V Helmu poveže Kubernetesove sonde (liveness, readiness) in konfiguracijo (ConfigMap, Secret). |

**Faza je končana, ko** Kubernetes spremlja zdravje vseh štirih storitev, nastavitev spremeniva med delovanjem brez ponovne gradnje in preizkusiva primere iz dokumentacije API. Nato izvedeva generalko predstavitve.

**Zahteve:** #5, #11, #14 → **skupaj 70**

## Poročilo (40 % ocene)

Poročilo piševa sproti: ob koncu vsake faze vsak opiše zahteve, ki jih je v tej fazi zaključil. Zahteva prinese točke v poročilu le, če je ustrezno opisana in analizirana. Za vsako zahtevo zapiševa:

- kaj sva naredila in s katerim orodjem,
- zakaj sva izbrala ta pristop (in kaj sva zavrnila),
- kako sva preverila, da deluje (posnetek zaslona, ukaz, izpis),
- omejitve in kaj bi izboljšala.

Pri posameznih zahtevah ne pozabiva:

- **#9** – kako je izvedena avtentikacija do LLM API-ja (API ključ v Secret).
- **#13** – razlaga, kako izolacija storitev zmanjša vpliv napake na celoten sistem.
- **#18** – razlogi pri dogodkih:
  - NATS JetStream namesto Kafke: promet je majhen in gruča teče na kreditu Azure for Students, NATS pa je en majhen strežnik z vgrajeno trajnostjo, ponovno dostavo in deduplikacijo; cena je, da ni Debeziuma, zato outbox z anketiranjem,
  - meritve in spremembe stanja so ločeni dogodki; enako loči Azure IoT Hub (telemetrija in device twin),
  - CloudEvents z verzijo v tipu, outbox proti izgubi dogodka, DLQ za neveljavna sporočila,
  - izboljšava: dnevni povzetki porabe in brisanje starih meritev, da bi graf lahko pokril poljubno dolgo obdobje (zdaj je obdobje omejeno glede na interval).
- **#2** – vstopna točka z Gateway API in ne z Ingressom, ker Ingress-NGINX od marca 2026 ne dobiva več popravkov.
- **#14** – seznam vseh konfiguracijskih parametrov vsake storitve z namenom in privzeto vrednostjo ter viri konfiguracije (okoljske spremenljivke, ConfigMap, Secret).

## Končna predstavitev (40 % ocene)

Kratek pregled arhitekture in demonstracija delujočega sistema. Izpostaviti morava vsaj eno zahtevo iz vsake skupine:

- **konfiguracijske:** #8 Namestitev v oblak ali #6 CI/CD (sprememba v `main` → javna aplikacija),
- **funkcionalne:** #13 Izolacija napak (izpad LLM-ja, aplikacija deluje naprej),
- **tehnološke:** #18 NATS JetStream ali #17 GraphQL in gRPC,
- **dodatne:** #22 Terraform, če ga izvedeva.

## Rezerva in neobvezno

Lotiva se jih šele, ko je faza 5 končana ali če kakšna zahteva ne bo delovala.

| Zahteva | Točke | Opomba |
| --- | --- | --- |
| #20 Zbiranje metrik | 6 | Prometheus + Grafana; najcenejša rezerva. |
| #19 Centralizirano beleženje dnevnikov | 6 | Fluent Bit + Loki/Grafana; zahteva tudi **opozorila** na vzorce v dnevnikih. Dokler je ne izvedeva, škatle »logs« ni na shemi. |
| #22 Terraform | +3 | Dodatne točke, smiselno skupaj s fazo 4. |
| #24 IAM (Keycloak) | +4 | Prijava v vmesnik prek OIDC; lastne kode za gesla in žetone ne piševa. Do takrat vmesnik brez prijave. |
| #23 API Gateway | +8 | Envoy Gateway, ki ga že uporabljava za vstopno točko, z dodanim TLS, preverjanjem JWT iz Keycloaka in omejevanjem prometa. |
| Resnična naprava | – | Senzor okna prek Home Assistanta: avtomatizacija z `rest_command` pošlje vrednost na javni endpoint `device-service` ob spremembi in vsaj vsako minuto. Oblak ne more sam poklicati v domače omrežje, zato mora pobudo dati Home Assistant. Ni pogoj za točke. |
