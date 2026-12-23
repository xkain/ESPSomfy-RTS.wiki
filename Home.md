<p align="center">
 <img width="100%" alt="ESPSomfy-RTS — Firmware pour ESP32 + CC1101, 433 MHz" src="https://raw.githubusercontent.com/xkain/ESPSomfy-RTS/main/images/banner.png" />
</p>

<h1 align="center">Wiki ESPSomfy-RTS</h1>
<p align="center"><b>Une interface moderne et multilingue pour piloter simplement vos équipements RTS 433 MHz.</b></p>

---

> [!IMPORTANT]
> **La documentation a déménagé, et elle s'est bien enrichie !** Tout est désormais sur le **[nouveau site de documentation →](https://xkain.github.io/ESPSomfy-RTS/guide/)**
>
> **The documentation has moved, and it has grown!** Everything now lives on the **[new documentation site →](https://xkain.github.io/ESPSomfy-RTS/guide/en/)**
>
> * **Une documentation pour chaque version du firmware :** [v2.x](https://xkain.github.io/ESPSomfy-RTS/guide/v2/) ou [v3.x](https://xkain.github.io/ESPSomfy-RTS/guide/v3/).<br>**Documentation for each firmware version:** [v2.x](https://xkain.github.io/ESPSomfy-RTS/guide/en/v2/) or [v3.x](https://xkain.github.io/ESPSomfy-RTS/guide/en/v3/).
> * **Votre domotique :** [Home Assistant](https://xkain.github.io/ESPSomfy-RTS/guide/home-assistant/), de l'installation aux [automatisations](https://xkain.github.io/ESPSomfy-RTS/guide/home-assistant/automations/), MQTT, API REST, et [bientôt Gladys Assistant](https://xkain.github.io/ESPSomfy-RTS/guide/integrations/).<br>**Your smart home:** [Home Assistant](https://xkain.github.io/ESPSomfy-RTS/guide/en/home-assistant/), from installation to [automations](https://xkain.github.io/ESPSomfy-RTS/guide/en/home-assistant/automations/), MQTT, REST API, and [soon Gladys Assistant](https://xkain.github.io/ESPSomfy-RTS/guide/en/integrations/).
> * **Des outils en ligne :** [installer le firmware](https://xkain.github.io/ESPSomfy-RTS/guide/tools/web-installer/) ou [lire les journaux](https://xkain.github.io/ESPSomfy-RTS/guide/tools/serial-logs/) depuis votre navigateur.<br>**Online tools:** [install the firmware](https://xkain.github.io/ESPSomfy-RTS/guide/en/tools/web-installer/) or [read the logs](https://xkain.github.io/ESPSomfy-RTS/guide/en/tools/serial-logs/) from your browser.
> * **De l'aide :** une [FAQ](https://xkain.github.io/ESPSomfy-RTS/guide/faq/) et la liste des [télécommandes compatibles](https://xkain.github.io/ESPSomfy-RTS/guide/hardware/compatible-remotes/).<br>**Help:** an [FAQ](https://xkain.github.io/ESPSomfy-RTS/guide/en/faq/) and the list of [compatible remotes](https://xkain.github.io/ESPSomfy-RTS/guide/en/hardware/compatible-remotes/).
> * **Plus agréable à lire :** recherche intégrée, thème clair ou sombre, en français et en anglais.<br>**Easier to read:** built-in search, light or dark theme, in French and English.
>
> Ce wiki n'est plus mis à jour et fermera à terme.<br>This wiki is no longer updated and will eventually close.

<p align="center">
  <a href="https://xkain.github.io/ESPSomfy-RTS/guide/v2/"><img alt="Documentation v2.x" src="https://img.shields.io/badge/Documentation-v2.x-1f6feb?style=for-the-badge"></a>
  <a href="https://xkain.github.io/ESPSomfy-RTS/guide/v3/"><img alt="Documentation v3.x" src="https://img.shields.io/badge/Documentation-v3.x-6e7781?style=for-the-badge"></a>
</p>

> [!TIP]
> **Vous avez acheté un boîtier ?** Il est livré préconfiguré, en v2.x. Tout est dans **[la notice de votre boîtier →](https://xkain.github.io/ESPSomfy-RTS/guide/boitiers/fiche-v2/)**

### À propos du projet
Ce projet est un fork du firmware de **[rstrouse](https://github.com/rstrouse/ESPSomfy-RTS)**. Il conserve 100% de la fiabilité du protocole RTS original tout en offrant une interface utilisateur simplifiée et entièrement repensée.

---

## Guide de configuration

### 1. Matériel
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Préparez votre boîtier ou fabriquez-le</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Boîtiers-préassemblés">Boîtiers préassemblés</a></b> <img width="14" height="14" alt="leboncoin-fr" src="https://github.com/user-attachments/assets/3200f61d-901e-4c69-b70b-36d3df104761" /> : Fiche technique et assistant d'auto-configuration pour votre boîtier prêt à l'emploi.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Composants">Composants</a></b> : Liste du matériel requis pour fabriquer un appareil ESPSomfy-RTS.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Contrôle-des-moteurs-avec-GPIO">Contrôle via GPIO</a></b> : Raccordement de boutons et commandes physiques.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Guide-d'installation">Guide d'installation</a></b> : Installer le firmware par USB depuis le navigateur — <a href="/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#3-télécharger-la-bonne-image">choisir l'image de votre ESP32</a>, <a href="/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#5-flasher-par-usb">flasher</a>, et <a href="/xkain/ESPSomfy-RTS/wiki/Guide-d'installation#7-si-vous-veniez-du-firmware-de-rstrouse">arriver depuis le firmware de rstrouse</a>.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 2. Premiers pas
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Découvrez l'interface et configurez votre appareil</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Tableau-de-bord">Tableau de bord</a></b> : L'écran d'accueil — le filtre par pièce, les cartes de groupe et <a href="/xkain/ESPSomfy-RTS/wiki/Tableau-de-bord#8-les-cartes-déquipement">les cartes d'équipement</a>, boutons, témoins et <a href="/xkain/ESPSomfy-RTS/wiki/Tableau-de-bord#9-les-deux-fenêtres-glissantes">fenêtres de positionnement</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Connexion">Connexion</a></b> : Onglet <i>Réseau</i> — procédure pour vous connecter en <a href="/xkain/ESPSomfy-RTS/wiki/Connexion#utiliser-une-connexion-wifi">Wi-Fi</a> et/ou en<a href="/xkain/ESPSomfy-RTS/wiki/Connexion#utiliser-une-connexion-ethernet"> Ethernet</a> à votre réseau, et <a href="/xkain/ESPSomfy-RTS/wiki/Connexion#lappareil-ne-rejoint-pas-mon-wi-fi">que faire si la connexion échoue</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique">DHCP / IP Statique</a></b> : Onglet <i>Réseau</i> — donner à l'appareil une adresse IP qui ne change plus, par <a href="/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique#la-bonne-méthode--la-réservation-dhcp">réservation DHCP</a> ou en <a href="/xkain/ESPSomfy-RTS/wiki/DHCP-et-IP-Statique#lip-statique-utilisateurs-avancés">IP statique</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Options">Options</a></b> : Onglet <i>Système</i> — nom d'hôte, fuseau horaire, langue et apparence de l'interface.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Sécurité">Sécurité</a></b> : Onglet <i>Système</i> — protéger l'accès par code PIN ou mot de passe, et choisir <a href="/xkain/ESPSomfy-RTS/wiki/Sécurité#2-configuration-sécurisée-uniquement">l'étendue de la protection</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Firmware">Firmware</a></b> : Onglet <i>Système</i> — état de l'appareil, <a href="/xkain/ESPSomfy-RTS/wiki/Firmware#3-les-mises-à-jour">mises à jour</a> et <a href="/xkain/ESPSomfy-RTS/wiki/Firmware#sauvegarde-et-restauration">sauvegarde et restauration</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Mettre-à-jour">Mettre à jour</a></b> : Les trois fenêtres de mise à jour en détail, <a href="/xkain/ESPSomfy-RTS/wiki/Mettre-à-jour#2-les-fichiers-dune-release">les fichiers publiés par une <i>release</i></a> et <a href="/xkain/ESPSomfy-RTS/wiki/Mettre-à-jour#le-passage-entre-les-v2xx-et-la-v3">le passage entre les v2.x.x et la v3</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio">Configurer la Radio</a></b> : <a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio#assignation-gpio">Assignation des GPIO</a> et <a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio#accorder-la-radio">réglage des fréquences</a>, avec un cas concret si <a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio#exemple--6-équipements-sur-8-répondent">certains équipements ne répondent pas</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Journaux-Radio">Journaux Radio</a></b> : Lire les trames reçues, <a href="/xkain/ESPSomfy-RTS/wiki/Journaux-Radio#identifier-le-protocole-colonne-bits">identifier le protocole</a> de vos moteurs et <a href="/xkain/ESPSomfy-RTS/wiki/Journaux-Radio#guide-de-dépannage">dépanner la radio</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Balayage-de-Fréquence">Balayage de Fréquence</a></b> : Mesurer la fréquence réelle d'une télécommande.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 3. Votre installation RTS
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(163, 113, 247, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Créez votre installation virtuelle, liez vos moteurs et télécommandes</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Pièces-(Rooms)">Pièces (Rooms)</a></b> : Organiser et découper votre maison par zones.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS">Équipements</a></b> : Ajouter vos volets ou stores et gérer l'<b><a href="/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#5-appairer-le-moteur">Appairage</a></b>, les <b><a href="/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#6-lier-vos-télécommandes-physiques">Télécommandes</a></b> ou les <b><a href="/xkain/ESPSomfy-RTS/wiki/EQUIPEMENTS#8-définir-le-code-tournant">Rolling Codes</a></b>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)">Groupes</a></b> & <b><a href="/xkain/ESPSomfy-RTS/wiki/RÉPÉTEUR-(Repeaters)">Répéteurs</a></b> : Centraliser vos commandes et étendre la portée du signal radio.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/TÉLÉCOMMANDE-VIRTUELLE(Virtual-Remote)">Télécommande Virtuelle</a></b> : Simuler un émetteur physique depuis l'interface.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 4. Intégrations & domotique
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(46, 160, 67, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Connectez vos volets à vos serveurs et applications externes</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Intégrations">Intégrations</a></b> : <a href="/xkain/ESPSomfy-RTS/wiki/Intégrations#options-de-connectivité-disponibles">Vue d'ensemble</a> des services vers d'autres systèmes, et l'<a href="/xkain/ESPSomfy-RTS/wiki/Intégrations#interface-rest-api">interface REST (API)</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/MQTT">MQTT</a></b> : <a href="/xkain/ESPSomfy-RTS/wiki/MQTT#sujets-publiés-published-topics">Sujets publiés</a>, <a href="/xkain/ESPSomfy-RTS/wiki/MQTT#sujets-souscrits-subscribed-topics">sujets souscrits</a> et <a href="/xkain/ESPSomfy-RTS/wiki/MQTT#auto-découverte-mqtt-auto-discovery">auto-découverte</a>.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Home-Assistant">Home Assistant</a></b> : <a href="/xkain/ESPSomfy-RTS/wiki/Home-Assistant#installation-via-hacs">Installation via HACS</a> de l'intégration dédiée et compatibilité avec celle de rstrouse.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

---

## Maintenance & reset
* **[Factory Reset](/xkain/ESPSomfy-RTS/wiki/Factory-Reset)** : Outil de réinitialisation pour restaurer l'appareil à son état "out-of-the-box" à deux paliers.
* **[Moniteur série](/xkain/ESPSomfy-RTS/wiki/Journaux-du-port-serie)** : Comment se connecter au port série de l'appareil depuis un navigateur web ou d'autres outils.
* **[Anatomie du fichier de sauvegarde](/xkain/ESPSomfy-RTS/wiki/Anatomie-Fichier-de-Sauvegarde)** : Le format interne d'un fichier `.backup`, enregistrement par enregistrement, pour qui veut l'inspecter, l'éditer à la main ou le scripter.

