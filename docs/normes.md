# Conformité

> Ce qui est exigible, à partir de quand, et où passe la frontière entre un prototype personnel et un produit diffusé. À lire avant d'espérer distribuer quoi que ce soit.

## La frontière

Le droit ne traite pas de la même façon un objet qu'on fabrique pour soi et un objet qu'on met sur le marché. **La mise sur le marché** — vendre, mais aussi céder à titre gratuit — déclenche l'ensemble des obligations : marquage CE, déclaration de conformité, dossier technique, responsabilité du fabricant.

Un prototype gardé pour soi n'y est pas soumis. Deux réserves qui pèsent lourd sur ce projet précis :

- **L'assurance.** Un appareil non certifié encastré dans un mur est le point sur lequel un assureur s'arrête en cas de sinistre électrique. Ce risque existe même sans aucune diffusion.
- **La transmission.** Laisser l'objet en place pour un occupant suivant revient à lui céder un appareil : c'est exactement ce que le prototype ne permet pas.

Autrement dit, l'usage visé — encastré, durable, transmis — est celui qui exige le plus de rigueur, alors même qu'il ne passe par aucune vente.

## Ce que couvre le marquage CE

| Directive | Ce qu'elle vérifie |
|---|---|
| **LVD** (basse tension) | Isolation, distances de fuite et d'isolement, échauffement, tenue mécanique, protection contre les contacts directs |
| **CEM** | L'appareil ne pollue pas son environnement électromagnétique, et supporte le sien |
| **RED** (équipements radio) | Le respect des règles d'usage du spectre 2,4 GHz |
| **RoHS** | Absence de substances interdites |

Ce sont ces essais, et non l'électronique, que financent les quinze euros d'un module du commerce.

S'y ajoutent les normes produit du matériel d'installation — la conformité d'un socle de prise 2P+T à la norme applicable, et l'intégration dans une installation régie par la **NF C 15-100**.

## La certification Zigbee

Le logo Zigbee et l'usage du nom relèvent de la **Connectivity Standards Alliance** : adhésion, certification du produit, essais d'interopérabilité.

Rien n'empêche techniquement un appareil non certifié de fonctionner sur un réseau Zigbee — les clusters ZCL sont publics et Zigbee2MQTT n'exige aucune certification. La certification conditionne le **droit d'afficher la marque**, pas la capacité à communiquer. Pour un projet libre non commercialisé, elle n'est donc pas sur le chemin critique.

## Conséquence sur la stratégie du projet

Le jalon 1 — les composants `switch` et `sensor` du Zigbee d'ESPHome — **n'est concerné par aucune de ces obligations** : c'est du logiciel, diffusé sous licence libre, sans matériel mis sur le marché. Il apporte pourtant l'essentiel de la valeur, puisqu'il débloque tous ceux qui voudront construire un appareil Zigbee libre, prise ou non.

C'est la raison pratique de commencer par là : **le seul jalon qui traverse un mur normatif est le dernier**, et rien n'oblige à l'atteindre pour que le projet ait servi.

Si la question de la diffusion se pose un jour, la voie réaliste n'est pas de certifier soi-même mais de publier les plans et de laisser un fabricant existant les industrialiser — c'est le modèle qu'a suivi le [ZLinky_TIC](https://github.com/fairecasoimeme/Zlinky_TIC), conçu en ouvert puis produit par Lixee.

---

*Fait partie du projet [openzplug](../README.md)*
