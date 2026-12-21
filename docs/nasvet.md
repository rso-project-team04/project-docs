# Nasvet za varčevanje

Uporabnik klikne *Predlagaj prihranek* in dobi predloge, kako prilagoditi urnike. Nasvet pripravi `insights-service` (faza 3).

## Potek

```mermaid
sequenceDiagram
    actor U as Uporabnik
    participant UI as Angular UI
    participant I as insights-service
    participant T as telemetry-service
    participant A as automation-service
    participant D as device-service
    participant L as LLM API
    U->>UI: Predlagaj prihranek
    UI->>I: REST
    par hkrati
        I->>T: gRPC: povzetek za 7 in 30 dni
    and
        I->>A: GraphQL: aktivni urniki
    and
        I->>D: REST: imena naprav
    end
    I->>L: zbrani podatki in pravila
    L-->>I: predlogi
    I->>I: preveri predloge, izračuna prihranek
    I-->>UI: predlogi
    U->>UI: Uporabi
    UI->>A: REST: nov urnik
```

## Kaj dobi LLM

| podatek | od kod |
| --- | --- |
| poraba po urah dneva, ločeno za delavnik in vikend | `telemetry-service` |
| aktivni urniki | `automation-service` |
| imena naprav | `device-service` |
| cena elektrike po urah dneva, ločeno za delavnik in vikend | nastavitev v `insights-service` |
| navade, npr. »Doma smo od 16. do 22. ure.« | uporabnik ob kliku, neobvezno, se ne shrani |

## Kaj je predlog

Naprava, dnevi (delavnik, vikend ali vsak dan), ure, ko naj bo ugasnjena, kratka razlaga in prihranek na mesec v kWh in evrih. Če se delo samo premakne, še nova ura začetka.

Primer: *Grelnik dela vsak dan od 0. do 6. ure. Ugasni ga ob 2. uri. Prihranek: 240 kWh na mesec.*

## Pravila

- Najprej iščemo nepotrebno delovanje, šele nato cenejše ure.
- Grelniku, klimi in lučem samo skrajšamo delovanje, ker toploto in svetlobo rabimo takrat, ko smo doma. Bojler, pralni stroj in polnjenje avta lahko premaknemo. Hladilnika se ne dotikamo.
- Prihranek izračuna `insights-service` (kWh v uri × cena v tej uri), ne LLM.
- Predlog z neznano napravo, napačno uro ali brez prihranka zavržemo.
- LLM ničesar ne spremeni sam. Urnik nastane šele, ko uporabnik klikne *Uporabi*.

## Če kaj ne dela

| ne dela | uporabnik vidi |
| --- | --- |
| LLM ali `telemetry-service` | »Priporočilo trenutno ni na voljo« |
| `automation-service` | nasvet z opombo, da urnikov ni bilo mogoče prebrati |
| `device-service` | »Priporočilo trenutno ni na voljo«, ker brez imen ne vemo, katera naprava je hladilnik |

Če ne dela LLM, `telemetry-service` ali `insights-service`, ročni vklop in urniki delujejo naprej.

## Zakaj tako

| odločitev | razlog | zavrnili smo |
| --- | --- | --- |
| gumb | brez baze in časovnika, enostavno pokažemo tudi izpad | samodejno tedensko priporočilo |
| povzetek izračuna `telemetry-service` | podatke ima pri sebi, prenese se malo | pošiljanje surovih meritev LLM-ju |
| cene po urah | nekateri ceniki so cenejši podnevi, ure se spreminjajo | samo delitev na dan in noč |
| imena iz `device-service` | ime je njegov podatek | shranjevanje imen v `telemetry-service` |

## Pozneje

Prazniki, omrežnina in iste cene po urah na strani *Poraba*.
