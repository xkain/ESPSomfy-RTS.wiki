### Nouvelle documentation
* **[Documentation v2.x](https://xkain.github.io/ESPSomfy-RTS/guide/v2/)**
* [Documentation v3.x](https://xkain.github.io/ESPSomfy-RTS/guide/v3/)
* [Notice des boîtiers](https://xkain.github.io/ESPSomfy-RTS/guide/boitiers/fiche-v2/)
* [English](https://xkain.github.io/ESPSomfy-RTS/guide/en/)

---

### [[Home]]

---

### Matériel
* [[Boîtiers préassemblés]]
* [[Composants]]
* [[Contrôle-des-moteurs-avec-GPIO]]

---

### Installation
* [[Guide d'installation]]
  * [Télécharger la bonne image](/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#3-télécharger-la-bonne-image)
  * [Flasher par USB](/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#5-flasher-par-usb)
  * [Premier démarrage](/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#6-premier-démarrage)
  * [Venir du firmware de rstrouse](/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#7-si-vous-veniez-du-firmware-de-rstrouse)

---

[Factory Reset](/xkain/ESPSomfy-RTS/wiki/Factory-Reset)

[Moniteur série](/xkain/ESPSomfy-RTS/wiki/Journaux-du-port-serie)

[Anatomie Fichier de Sauvegarde](/xkain/ESPSomfy-RTS/wiki/Anatomie-Fichier-de-Sauvegarde)

---

* [[Tableau de bord]]
  * [Les cartes d'équipement](Tableau-de-bord#8-les-cartes-déquipement)
  * [Les deux fenêtres glissantes](Tableau-de-bord#9-les-deux-fenêtres-glissantes)

---

### 💻 Configuration Interface
* **Configurer le Système**
  * [[Options]]
  * [[Sécurité]]
  * [[Firmware]]
    * [Sauvegarde et restauration](Firmware#sauvegarde-et-restauration)
  * [[Mettre à jour]]
    * [Les fichiers d'une release](Mettre-à-jour#2-les-fichiers-dune-release)
    * [GitHub mise à jour](Mettre-à-jour#3-github-mise-à-jour)
    * [Passage entre les v2.x.x et la v3](Mettre-à-jour#le-passage-entre-les-v2xx-et-la-v3)
* **Configurer le Réseau**
  * [[Connexion]]
    * [WI-FI](/xkain/ESPSomfy-RTS/wiki/Connexion#utiliser-une-connexion-wifi)
    * [Ethernet](/xkain/ESPSomfy-RTS/wiki/Connexion#utiliser-une-connexion-ethernet)
    * [Dépannage Wi-Fi](/xkain/ESPSomfy-RTS/wiki/Connexion#lappareil-ne-rejoint-pas-mon-wi-fi)
  * [DHCP / IP Statique](/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique)
    * [Réservation DHCP](/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique#la-bonne-m%C3%A9thode--la-r%C3%A9servation-dhcp)
    * [IP statique](/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique#lip-statique-utilisateurs-avanc%C3%A9s)
* **Configurer Somfy**
  * [[Pièces (Rooms)]]
  * [[EQUIPEMENTS]]
    * [Les temps de course](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#3-les-temps-de-course)
    * [Appairer le moteur](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#5-appairer-le-moteur)
    * [Lier vos télécommandes](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#6-lier-vos-télécommandes-physiques)
    * [Lier un capteur](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#7-lier-un-capteur)
    * [Définir le code tournant](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#8-définir-le-code-tournant)
  * [[GROUPES (Groups)]]
    * [Créer un groupe](/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)#2-créer-un-groupe)
    * [Les paramètres](/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)#3-les-paramètres)
    * [Associer un équipement](/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)#4-associer-un-équipement)
    * [Retirer un équipement](/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)#5-retirer-un-équipement)
  * [[RÉPÉTEUR (Repeaters)]]
  * [[TÉLÉCOMMANDE VIRTUELLE(Virtual Remote)]]
* **Configurer la Radio**
  * [[Configurer la Radio]]
    * [Assignation GPIO](Configurer-la-Radio#assignation-gpio)
    * [Accorder la radio](Configurer-la-Radio#accorder-la-radio)
    * [Exemple : 6 sur 8 répondent](Configurer-la-Radio#exemple--6-équipements-sur-8-répondent)
  * [[Journaux Radio]]
    * [Identifier le protocole](Journaux-Radio#identifier-le-protocole-colonne-bits)
    * [Dépannage](Journaux-Radio#guide-de-dépannage)
  * [[Balayage de Fréquence]]

---

### Intégration
* **[[Intégrations]]**
  * [Options de connectivité](Intégrations#options-de-connectivité-disponibles)
  * [API REST](Intégrations#interface-rest-api)
* **[[MQTT]]**
  * [Sujets publiés](MQTT#sujets-publiés-published-topics)
  * [Sujets souscrits](MQTT#sujets-souscrits-subscribed-topics)
  * [Auto-Découverte](MQTT#auto-découverte-mqtt-auto-discovery)
* **[[Home Assistant]]**
  * [Installation via HACS](Home-Assistant#installation-via-hacs)
  * [Intégration de rstrouse](Home-Assistant#compatibilité-avec-lintégration-de-rstrouse-espsomfy-rts-ha)