# Configuration Avancée de la Radio (CC1101)

Le module CC1101 est un émetteur-récepteur polyvalent. Cette section vous permet de l'aligner parfaitement avec vos moteurs Somfy RTS.

<p align="center">
  <img alt="Configuration Radio" src="https://github.com/user-attachments/assets/edcaadef-c328-4997-96a6-1ec81938a141" width="800" />
</p>

### Protocoles et Valeurs par Défaut
Ces réglages définissent les paramètres appliqués **par défaut** lors de l'ajout de tout nouveau moteur (sans affecter les moteurs déjà enregistrés).

* **Radio** : Désactivée par défaut pour vous permettre de valider vos broches GPIO avant la mise en service.
* **Protocole** : Choisissez entre **RTS** (standard), **RTW** ou **RTV**.
* **Bit** : Standardisé à **56-BIT** pour le RTS, option **80-BIT** disponible selon vos équipements.

> [!CAUTION]
> **Utilisateurs Ethernet :** Assurez-vous qu'aucune broche radio n'est partagée avec votre module Ethernet (PHY), car cela pourrait endommager physiquement les composants.

---

### Assignation des GPIO
Depuis la version `v2.5.0`, un sélecteur de profil facilite grandement la configuration :

1. **Par défaut** : `SCLK:18 | CSN:5 | MOSI:23 | MISO:19 | TX:13 | RX:12`
2. **CC1101 - ESP32-D1** : `SCLK:18 | CSN:5 | MOSI:23 | MISO:19 | TX:21 | RX:22`
3. **Définir manuellement** : Pour personnaliser intégralement le brochage selon vos besoins spécifiques.

<p align="center">
  <img width="800" alt="Sélecteur GPIO" src="https://github.com/user-attachments/assets/2ce05dc2-bb73-4606-aca2-4a28db87ac4c" />
</p>

> [!NOTE]
> **Interface SPI :** Les broches **SCLK, CSN, MOSI et MISO** doivent correspondre exactement au câblage physique. Si le message *"Radio not Initialized"* persiste, vérifiez ces paramètres en priorité.

* **GDO0 / GDO2** : La transmission (TX) se fait obligatoirement via **GDO0**. La réception (RX) peut se faire sur GDO0 ou GDO2.
* **Mode Multiplexé (Conseillé)** : Économisez une broche en reliant uniquement **GDO0** et en configurant RX et TX sur le même numéro de GPIO. L'appareil commutera automatiquement la fonction.
* **Astuce diagnostic** : Si le RSSI s'agite mais qu'aucune commande n'est détectée, vos broches RX et TX sont probablement inversées.

---

### Diagnostic RSSI
Le **RSSI** est votre indicateur de force du signal :
* **Le Score** : Plus il est proche de 0, plus le signal est pur (ex: **-20dBm** = excellent, **-90dBm** = limite de rupture).
* **Le Compteur** : Le petit nombre à côté indique le nombre de trames reçues, idéal pour tester la réactivité de vos télécommandes.

---

### Réglages Fins et Calibration
Utilisez les **sliders** pour les ajustements globaux, ou les boutons **<** **>** pour une précision maximale. Les sélecteurs `1` `10` `100` permettent de définir le pas d'incrémentation.

> [!TIP]
> Des **info-bulles (?)** sont disponibles à côté de chaque réglage pour vous rappeler leur fonction.

<p align="center">
  <img alt="Interface Radio Complète" src="https://github.com/user-attachments/assets/5c6a5a81-04b0-4d18-9f03-c9eb4a826b26" width="800" />
</p>

* **Fréquence de Base** : Standard RTS à **433.420 MHz**. Certains moteurs utilisent le **433.920 MHz**.
* **Largeur de bande RX** : La "taille des oreilles" du module. Plus elle est étroite, moins il y a de parasites, mais plus la fréquence doit être précise.
* **Déviation de Fréquence** : Définit l'écart nécessaire pour distinguer un signal du bruit ambiant.
* **TX Puissance** : Réglée à **10dBm** par défaut. Peut être montée à 12dBm si vos volets sont très éloignés.

> [!TIP]
> Si vos télécommandes d'origine fonctionnent mais que l'ESPSomfy-RTS reste sourd, lancez un **Balayage des fréquences** pour compenser une éventuelle dérive du quartz de votre module CC1101.