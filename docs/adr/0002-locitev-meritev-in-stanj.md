# ADR-0002: Ločeni dogodki za meritve in spremembe stanja

Status: sprejeto (2026-12-03)

## Kontekst
Naprave pošiljajo dve vrsti podatkov. Meritve (moč, temperatura) so vzorci, ki pridejo redno. Stanja (vklop, svetlost) se spremenijo redko, veljajo do naslednje spremembe in imajo vzrok: uporabnik, urnik ali naprava sama.

## Odločitev
Dva tipa dogodkov: `MeritevIzmerjena` na `telemetry.<deviceId>.<metric>` in `StanjeNapraveSpremenjeno` na `device.<deviceId>.state.<attribute>`. Samo sprememba stanja ima polje `trigger`. Pravilo: kar lahko nastaviš z ukazom, je stanje, drugače je meritev.

Enako loči tudi Azure IoT Hub: telemetrija so meritve, device twin pa stanje naprave.

## Posledice
+ nobenega polja, ki bi veljalo samo za nekatere meritve
+ telemetry-service ve, kaj povpreči (meritve) in kaj riše stopničasto (stanja)
+ na spremembe stanja se lahko odzovejo druge storitve, ne da bi brale vse meritve
- dve obliki, dva consumerja in dve tabeli namesto ene
