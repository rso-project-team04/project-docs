# ADR-0007: Gateway API namesto Ingressa

Status: sprejeto (2026-12-03)

## Kontekst
Vmesnik kliče storitve prek ene vstopne točke. Ingress-NGINX od marca 2026 ne dobiva več popravkov, Ingress API se ne razvija več; projekt Kubernetes priporoča Gateway API.

## Odločitev
Usmerjanje opišemo z Gateway API (`Gateway` in `HTTPRoute` za vsako storitev), implementacija je Envoy Gateway.

## Posledice
+ vsaka storitev v svojem chartu doda svojo `HTTPRoute`
+ Envoy Gateway zna tudi preverjanje JWT, omejevanje prometa in TLS, zato lahko pozneje pokrije zahtevo 23 (API Gateway, +8)
- še ena komponenta, ki jo je treba namestiti v gručo
