# Cahier des charges

> Les exigences du produit, arrêtées le 2026-08-31. Elles servent deux usages : concevoir cette prise, et servir de grille pour choisir un modèle du commerce en attendant qu'elle existe.

## Les exigences

| # | Exigence | Nature |
|---|---|---|
| **E1** | **Zigbee obligatoire**, multiprotocole si possible | Protocole |
| **E2** | Commande marche/arrêt à distance | Fonction |
| **E3** | **Fonctionne comme une prise ordinaire si non appairée** | Dégradation |
| **E4** | Encastrable dans le mur, plusieurs formes de façade imprimables | Format |
| **E5** | **Mesure ce qui est branché dessus**, quel que soit le câblage amont — repiquage en série et doubles prises inclus | Métrologie |
| **E6** | Fonctionne avec **phase et neutre seuls**, terre optionnelle | Électrique |

**E7, dérivée et non énoncée :** le logement cible a des circuits prises protégés à **20 A**. Un appareil calibré 16 A n'y est pas installable en série — c'est ce qui disqualifie toute la gamme Shelly. La cible est donc **20 A**, pas 16.

## Ce que chaque exigence impose

### E3 impose un relais bistable

Un relais monostable normalement ouvert exige du courant pour rester fermé : sans firmware ni alimentation de bobine, la prise est morte. C'est l'inverse de l'exigence.

Un **relais bistable** conserve sa position sans consommer, et se livre en position **fermée**. Il satisfait E3 par construction, et réduit la veille au passage — il n'y a pas de bobine maintenue sous tension.

> Le piège du bistable : s'il est laissé ouvert et que le firmware plante, la prise reste ouverte. Un **bouton physique agissant directement sur le relais**, en dehors du chemin logiciel, est donc une exigence induite et non un confort.

### E5 impose une topologie de bornier particulière

C'est le point de conception le plus discriminant, et celui qu'aucun module du commerce ne traite correctement.

```
                    ┌──── borne de passage ────► prise suivante (repiquage, NON mesuré)
   Phase entrante ──┤
                    └──── [shunt] ──── [relais] ──── socle de CE module (mesuré, commuté)
```

Il faut **trois bornes distinctes** côté phase : entrée, passage, charge. Le repiquage vers l'aval se branche **avant** le shunt, ce qui rend la mesure indépendante de tout ce qui est câblé plus loin. C'est exactement ce que E5 demande.

Un module ordinaire n'a que deux bornes — entrée et sortie — et mesure donc tout ce qui pend derrière lui. C'est ce qui rend son relevé inexploitable dès qu'une prise est repiquée sur une autre.

Pour une **double prise**, deux socles pontés sur une arrivée unique : les mesurer séparément suppose deux voies complètes, deux shunts et deux relais. Soit une variante à deux canaux, soit deux modules côte à côte — à trancher au jalon PCB.

### E6 impose que la terre traverse, sans jamais être simulée

L'alimentation en classe II, entre phase et neutre, va de soi. La difficulté est ailleurs : **si la terre est absente, la façade ne doit pas afficher une broche de terre**. Un socle 2P+T non raccordé se lit comme une prise sécurisée alors qu'elle ne l'est pas.

E4 offre la solution : deux façades, l'une 2P, l'autre 2P+T, la seconde n'étant montée que lorsque la terre est réellement présente et raccordée en traversée.

### E4 impose de n'imprimer que ce qui n'isole pas

Les filaments courants — PLA, PETG — ne sont pas ignifuges. **Aucune pièce imprimée ne doit assurer l'isolation du 230 V ni le maintien mécanique des contacts.**

La conséquence dessine l'architecture : la carte se loge derrière un **socle de prise du commerce**, pièce certifiée qui garde la responsabilité des contacts et de l'isolation ; l'impression 3D ne fournit que l'adaptation mécanique et l'habillage. C'est ce découpage qui rend « plusieurs formes disponibles » compatible avec un objet qui reste sûr.

### E1 : Zigbee par défaut, Matter en variante de firmware

Zigbee et Thread partagent la radio 802.15.4, mais les piles s'excluent : un ESP32-C6/H2 fait l'un **ou** l'autre, jamais les deux à la fois — le multiprotocole simultané des puces Silicon Labs est resté expérimental et son retrait est annoncé.

« Multiprotocole si possible » se lit donc : **une seule carte, deux firmwares**. Et le mode se choisit à la pose, ce qui suppose que le sélecteur soit accessible — les Shelly Gen4 échouent précisément là, leur bouton devenant inatteignable une fois encastrés.

## La tension principale du projet

Le volume. Il faut loger dans une boîte de 40 mm de profondeur, déjà occupée par les conducteurs :

- un relais **bistable 20 A** — sensiblement plus encombrant qu'un 16 A monostable,
- un bornier à **trois bornes** par pôle au lieu de deux,
- l'étage de mesure et son shunt,
- l'alimentation à découpage isolée,
- le microcontrôleur radio et son antenne, qu'il ne faut pas noyer dans le métal.

E5 et E7 poussent toutes deux au volume, E4 le contraint. **C'est ici que le projet peut échouer**, pas sur le firmware. À traiter dès le jalon PCB, avant tout investissement mécanique.

## Ce que ce cahier des charges disqualifie déjà

| Produit | Échoue sur |
|---|---|
| Shelly 1PM Gen4 | E7 (16 A), E5 (deux bornes), E1 (sélecteur inaccessible), E4 (module, pas prise) |
| Shelly 1PM Mini Gen3/Gen4 | E7 (8 A), plus les mêmes |
| Schneider Wiser Odace `S520559` | E7 (16 A), E5, E6 (socle 2P+T uniquement) |
| Prises enfichables Zigbee | **E4 seule** — E7 ne s'y applique pas, un appareil enfichable n'étant pas inséré dans l'installation fixe |

La dernière ligne explique la stratégie provisoire : **l'enfichable satisfait six exigences sur sept**, en n'échouant que sur E4. C'est ce qui équipe le laboratoire pendant que ce projet avance — voir la grille d'achat dans [prises.md](https://github.com/TheCrabe/setup-labo/blob/master/home-assistant/prises.md).

---

*Fait partie du projet [openzplug](../README.md)*
