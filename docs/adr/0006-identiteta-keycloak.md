# ADR-0006: Prijava prek Keycloaka

Status: predlagano (2026-12-03)

## Kontekst
Vmesnik ima prijavo z JWT, nobena storitev pa ne izdaja žetonov. Identiteta je generična subdomena: lastna storitev za prijavo je skoraj vedno napaka.

## Odločitev
Prijava gre prek Keycloaka (OIDC). Vmesnik dobi žeton od Keycloaka, storitve oziroma prehod (ADR-0007) ga preverijo. To je zahteva 24 (+4 dodatne točke).

Dokler Keycloak ni postavljen, vmesnik deluje brez prijave.

## Posledice
+ brez lastne kode za gesla in žetone
+ ista prijava velja za vse storitve
- še ena komponenta v gruči
