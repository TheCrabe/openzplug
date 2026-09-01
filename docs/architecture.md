# Architecture

> Les choix techniques et ce qui les contraint. Rien n'est figé tant que le jalon 2 n'a pas tourné sur un banc.

## La contrainte qui commande tout : le volume

Une prise encastrée vit dans une boîte de 71 mm de diamètre et 40 mm de profondeur, dont le fond est déjà occupé par les bornes et les conducteurs. Il faut y loger, isolés les uns des autres, une alimentation à découpage, un relais de puissance, un capteur de mesure et un microcontrôleur radio.

C'est cette contrainte, et non l'électronique, qui explique que les fabricants vendent surtout des micro-modules séparés — et c'est aussi ce que la Wiser Odace démontre franchissable.

## Microcontrôleur

**ESP32-H2.** Radio 802.15.4 avec SDK Zigbee ouvert, supporté par le composant Zigbee d'ESPHome, et rapporté plus fiable que l'ESP32-C6 sur la portée.

L'absence de WiFi sur le H2 est un avantage ici : elle interdit structurellement le repli sur une solution WiFi et garantit qu'il n'y a ni provisioning ni cloud à prévoir.

Alternative à garder ouverte : **nRF52840**, également supporté par le Zigbee d'ESPHome, plus mature en radio, mais écosystème et outillage différents.

## Mesure

**BL0942.** Puce de métrologie monophasée sur UART, sans calibration, moins de 1 % d'erreur, **déjà supportée par ESPHome**. C'est le composant qui demande le moins de travail.

| Alternative | Pourquoi on ne la retient pas d'emblée |
|---|---|
| HLW8012 | Sortie en fréquence, moins précise, calibration nécessaire |
| CSE7766 | Équivalent, moins répandu |
| ADE7953 | Nettement meilleure, deux canaux — à réexaminer si la précision à faible charge devient un critère |

Le point à valider au jalon 2 est justement **la précision sous 10 W** : c'est là que les prises bon marché décrochent, et c'est ce qui distinguerait ce produit.

## Alimentation

**Module AC-DC isolé de type HLK-PM01** — 5 V, environ 3 W, format compact et certifié. Prendre un module tout fait plutôt que de concevoir l'étage d'alimentation évite le poste le plus risqué et le plus normé de la carte.

La consommation propre de l'appareil est un critère du projet, pas un détail : un module Zigbee sur secteur doit rester sous ~0,4 W de veille pour tenir la comparaison avec les prises existantes.

## Commutation

**Relais bistable, calibré 20 A.** Les deux qualificatifs viennent du [cahier des charges](./cahier-des-charges.md) et ne sont pas négociables.

*Bistable*, parce que l'exigence E3 veut une prise passante tant qu'elle n'est pas appairée : un monostable normalement ouvert exige du courant pour conduire, ce qui rend l'objet inutilisable sans firmware. Le bistable conserve sa position sans consommer et se livre fermé. Bénéfice secondaire, il supprime la bobine maintenue sous tension et donc l'essentiel de la veille.

*20 A*, parce que le calibre doit être **supérieur ou égal à celui du disjoncteur** du circuit, et que le logement cible est protégé à 20 A. Un 16 A n'y serait pas coordonné : le disjoncteur ne protégerait pas l'appareil.

Deux précautions de dimensionnement subsistent :

- Un relais annoncé pour un courant en charge résistive ne le tient pas en charge inductive ou capacitive. Partir des charges réelles, jamais de la valeur de catalogue.
- Un **passage au zéro** limite l'arc et l'usure des contacts. Sans lui, la durée de vie d'un relais commutant régulièrement une charge lourde s'effondre.

Enfin, un **bouton physique doit agir sur le relais hors du chemin logiciel** : un bistable laissé ouvert par un firmware planté garde une prise morte, et c'est le seul recours.

## Bornier — la pièce qui décide de la métrologie

L'exigence E5 — mesurer sa propre charge quel que soit le câblage amont — se joue entièrement ici.

```
                    ┌──── borne de passage ────► prise suivante (repiquage, NON mesuré)
   Phase entrante ──┤
                    └──── [shunt] ──── [relais] ──── socle de ce module (mesuré, commuté)
```

**Trois bornes par pôle au lieu de deux.** Le repiquage se raccorde en amont du shunt, ce qui rend le relevé indépendant de tout ce qui est câblé plus loin. C'est ce qu'aucun module du commerce ne propose, et c'est ce qui rend leurs mesures inexploitables sur un circuit repiqué.

La terre, quand elle existe, traverse sans être commutée ni mesurée. Quand elle n'existe pas, la façade montée doit être la variante **2P** — jamais un socle 2P+T dont la broche ne serait raccordée à rien.

## Comportement attendu

| Exigence | Pourquoi |
|---|---|
| Relais **fermé** en l'absence de réseau Zigbee | La prise doit fonctionner comme une prise ordinaire pour quiconque n'a pas de domotique |
| État au retour du secteur **configurable**, `ON` par défaut | Une machine branchée dessus doit redémarrer seule après coupure |
| Commande locale possible sans coordinateur | Le réseau ne doit pas être dans le chemin critique |

La première ligne est ce qui rend l'objet transmissible : un occupant suivant hérite d'une prise qui marche, pas d'un appareil qu'il ne peut pas piloter.

## Firmware

**ESPHome**, dont le composant Zigbee doit d'abord gagner `switch` et `sensor` — c'est le jalon 1, et il est indépendant du matériel.

Écrire directement sur `esp-zigbee-sdk` reste possible, mais ferait perdre ce qui motive le choix d'ESPHome : la configuration déclarative, l'OTA, et une base d'utilisateurs capable de reprendre le projet.

---

*Fait partie du projet [openzplug](../README.md)*
