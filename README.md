# openzplug

> Une **prise murale encastrée, Zigbee natif, à mesure de consommation, sous firmware libre**. Ce produit n'existe pas : le matériel équivalent est propriétaire, et les firmwares libres qui savent commander un relais et mesurer une puissance sont tous en WiFi.
>
> Les exigences sont arrêtées — voir [cahier-des-charges.md](./docs/cahier-des-charges.md). Deux d'entre elles n'ont aucun équivalent sur le marché : **rester passante tant qu'elle n'est pas appairée**, et **mesurer sa seule charge quel que soit le câblage amont**.

## Le trou dans l'offre

Trois mondes existent, aucun ne se recouvre :

| Ce qui existe | Zigbee | Relais + mesure | Firmware libre | Prise murale encastrée |
|---|---|---|---|---|
| Schneider Wiser Odace `S520559` | ✅ natif | ✅ | ❌ propriétaire | ✅ |
| Shelly 1PM Gen4 | ⚠️ mode exclusif | ✅ | ❌ (flashable → repasse en WiFi) | ❌ micro-module |
| ESPHome + ESP32 (C3, S3…) | ❌ WiFi | ✅ | ✅ | ❌ |
| ESPHome Zigbee (depuis 2026.5) | ✅ natif | ❌ **`binary_sensor` seulement** | ✅ | ❌ |
| AeonLabs LK-EU01 (plans KiCad) | ❌ WiFi | ✅ | ✅ | ⚠️ prototype |

La dernière ligne du tableau est le vrai constat : **le chaînon manquant est logiciel avant d'être matériel**. Des prises 230 V mesurées, il en sort des milliers par jour. Ce qui n'existe pas, c'est un firmware libre capable d'exposer un relais et un compteur d'énergie *en Zigbee*.

## La conséquence sur l'ordre des travaux

Le chemin critique passe donc par ESPHome, pas par le fer à souder. Le composant Zigbee d'ESPHome sait publier un `binary_sensor` ; il lui manque `switch` et `sensor`. Les ajouter est du logiciel pur, sans risque électrique, testable sur une carte de développement à 10 €, et **utile à toute la communauté avant même qu'une prise existe**.

C'est le jalon 1, et il conditionne tous les autres.

## Jalons

| # | Jalon | Nature | Dépend de |
|---|---|---|---|
| **1** | `switch` et `sensor` Zigbee dans ESPHome | Logiciel, contribution upstream | — |
| 2 | Banc de validation : ESP32-H2 + BL0942 + relais, hors boîtier | Électronique basse tension puis 230 V | 1 |
| 3 | Carte intégrée au format mécanisme encastré | PCB, mécanique | 2 |
| 4 | Conformité | Normatif | 3 |

Le jalon 4 sépare l'usage personnel de la diffusion — voir [normes.md](./docs/normes.md). Rien n'oblige à l'atteindre pour que le projet ait servi.

## Ce que ce projet n'est pas

**Ce n'est pas la solution au besoin de métrologie du [crabelab](https://github.com/TheCrabe/setup-labo).** Ce lab doit mesurer ses machines maintenant, avec du matériel du commerce. Les deux sujets avancent séparément et ne doivent pas se bloquer l'un l'autre.

## Documentation

| Document | Contenu |
|---|---|
| [docs/cahier-des-charges.md](./docs/cahier-des-charges.md) | Les six exigences, ce que chacune impose, et ce qu'elles disqualifient déjà |
| [docs/etat-de-l-art.md](./docs/etat-de-l-art.md) | Ce qui existe, pourquoi rien ne convient, et pourquoi le vide est là |
| [docs/architecture.md](./docs/architecture.md) | Choix de SoC, de mesure, d'alimentation et de commutation |
| [docs/normes.md](./docs/normes.md) | CE, LVD, CEM, certification Zigbee — ce qui est exigible et quand |

## État

**Jalon 1 non commencé.** Rien n'est écrit, rien n'est commandé.

**Le nom est provisoire.** Une piste en lien avec [Atoll](https://github.com/TheCrabe) reste à trancher, autour des poissons de banc — un banc n'a pas de chef, chaque individu ne suit que ses voisins, et l'ensemble survit à la perte de n'importe lequel : c'est la description d'un réseau maillé Zigbee.
