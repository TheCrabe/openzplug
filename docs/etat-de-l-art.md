# État de l'art

> Pourquoi une prise murale Zigbee sous firmware libre n'existe pas, alors que chacune de ses briques existe séparément. Relevé d'août 2026.

## Le firmware libre est un monde WiFi

**ESPHome** et **Tasmota** sont les deux firmwares libres de référence. Tous deux tournent sur ESP8266 et ESP32, donc en WiFi. C'est cette dépendance qui explique tout le reste : un appareil sous firmware libre est, par construction, un appareil WiFi.

La raison est industrielle et non technique. Le WiFi s'est banalisé sur une famille de puces bon marché à SDK ouvert — les ESP d'Espressif — alors que Zigbee est resté éclaté sur quatre ou cinq silicons propriétaires : Silicon Labs EFR32, Texas Instruments CC26xx, NXP JN516x, Telink TLSR. Leurs stacks sont certifiées et leurs SDK souvent sous accord, ce qui décourage toute réimplémentation libre.

Il n'existe donc **aucun équivalent d'ESPHome dédié à Zigbee**. Les projets qu'on cite habituellement n'en sont pas :

| Projet | Ce que c'est réellement |
|---|---|
| `zigpy`, `zigbee-herdsman` | Bibliothèques **côté hôte** : elles pilotent le coordinateur, elles ne tournent pas dans l'appareil |
| Zigbee2MQTT, ZHA | Passerelles côté hôte, pour la même raison |
| PTVO | Générateur de firmware Zigbee pour puces TI — le plus proche historiquement, mais **non open source** et vieillissant |
| Firmwares Telink (pvvx) | Rétro-ingénierie appareil par appareil, pas un framework |
| Tasmota Zigbee (Z2T) | Fait de l'ESP une **passerelle** pilotant une puce Zigbee tierce, jamais un appareil Zigbee |

## Ce qui a changé en mai 2026

**ESPHome 2026.5.0** a intégré un composant Zigbee natif, sur les puces disposant d'une radio 802.15.4 : ESP32-C6, ESP32-H2, ESP32-C5 et nRF52. Les entités sont publiées comme clusters Zigbee standard et **reconnues automatiquement par ZHA et Zigbee2MQTT**.

C'est l'arrivée de l'ESP32-C6/H2, avec un SDK Zigbee ouvert, qui débloque la situation : pour la première fois, une puce Zigbee est programmable librement au même titre qu'un ESP WiFi.

**La limite actuelle est nette : `binary_sensor` uniquement.** Pas de `switch`, pas de `sensor` numérique, donc ni relais ni mesure de puissance. Un capteur d'ouverture est faisable aujourd'hui ; une prise commandée et mesurée ne l'est pas.

Retour de terrain à connaître : **l'ESP32-H2 se montre plus fiable que le C6**, certaines cartes C6 ne fonctionnant qu'à proximité immédiate du coordinateur.

## Le matériel qui existe, et pourquoi il ne suffit pas

### Schneider Wiser Odace `S520559`

Prise 2P+T encastrable, 16 A, **Zigbee 3.0 natif**, mesure de consommation, bornes automatiques. Alimentée en permanence, elle route le maillage.

C'est la preuve que l'objet est industriellement faisable au format d'un mécanisme encastré. Son firmware est propriétaire — ce qui, en Zigbee, **n'enferme pas** : l'interopérabilité vit dans les clusters ZCL standardisés, et Zigbee2MQTT dialogue avec l'appareil sans rien connaître de son firmware ni passer par un cloud. C'est la différence de fond avec le WiFi, où l'absence de protocole applicatif standard oblige chaque marque à inventer son API — et rend le reflashage nécessaire.

Réserve à lever avant tout achat : la compatibilité Zigbee2MQTT est rapportée comme fonctionnelle mais l'ajout du modèle a fait l'objet d'une [issue dédiée](https://github.com/Koenkk/zigbee2mqtt/issues/19560).

### Shelly 1PM / 2PM Gen4

Multiprotocole WiFi, Zigbee, Matter et Bluetooth, 16 A, mesure intégrée. Deux défauts rédhibitoires pour un usage encastré et durable :

- Le mode Zigbee se sélectionne par un **appui long de cinq secondes sur un bouton physique** — inaccessible une fois le module dans un mur.
- **L'OTA Zigbee n'est pas supporté** : toute mise à jour du firmware impose de repasser en WiFi, donc de démonter.

Et ce sont des micro-modules, pas des prises : ils se logent derrière une prise existante.

Attention au calibre, qui est le piège d'achat de la gamme : le **1PM Mini** Gen3/Gen4 est limité à **8 A / 1,8 kW**, insuffisant derrière une prise protégée en 16 ou 20 A — le disjoncteur ne protégerait pas le module. Le **1PM Gen4** non-Mini tient 16 A / 3,5 kW. Le **PM Mini Gen3** tient 16 A mais **ne commute pas** : c'est un compteur seul.

### AeonLabs LK-EU01

[Plans KiCad publiés](https://github.com/aeonSolutions/AeonLabs-HomeAutomation-110-220V-AC-Smart-Power-Outlet-Socket-LK-EU01) d'une prise 110-220 V à mesure de consommation, autour d'un ESP32-C3. C'est le projet ouvert le plus abouti sur ce format.

L'ESP32-C3 n'embarque pas de radio 802.15.4 : le projet est WiFi, et ne peut pas devenir Zigbee sans changer de SoC.

Pour la partie mesure seule, [OpenEnergyMonitor](https://github.com/openenergymonitor) publie également du matériel ouvert (emonTx, emonPi), mais sur un format de compteur, pas de prise.

## Conclusion

Chaque brique existe. Aucune combinaison ne couvre les quatre exigences à la fois — Zigbee natif, relais et mesure, firmware libre, format encastré. Le manque le plus court à combler n'est pas le matériel, largement industrialisé, mais **les composants `switch` et `sensor` du Zigbee d'ESPHome**.

---

*Fait partie du projet [openzplug](../README.md)*
