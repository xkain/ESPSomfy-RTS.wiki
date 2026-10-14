### [[Home]]

---

### Matériel
* [[Boîtiers préassemblés]]
* [[Composants]]
* [[Contrôle-des-moteurs-avec-GPIO]]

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
    * [Appairage (Pairing)](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#2-appairage-pairing)
    * [Liaison télécommande (Link Remote)](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#3-liaison-de-télécommande-link-remote)
    * [Liaison des Capteurs (Linking Sensors)](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#4-liaison-des-capteurs-linking-sensors)
    * [Définir Code (Rolling Code)](/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#5-définir-code-rolling-code)
  * [[GROUPES (Groups)]] 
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