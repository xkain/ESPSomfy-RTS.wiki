<p align="center">

<img width="1983"  alt="banniere-espsomfy-rts" src="https://github.com/user-attachments/assets/5ca16c9b-30c3-4e8d-a22f-fa5c69f0ec8f" />



 

<h1 align="center">Wiki ESPSomfy-RTS</h1>
<p align="center">🚀 <b>Un fork moderne, épuré et traduit pour piloter simplement vos équipements Somfy RTS.</b></p>

---

### 📖 À propos du projet
Ce projet est un fork du firmware de **[rstrouse](https://github.com/rstrouse/ESPSomfy-RTS)**. Il conserve 100% de la fiabilité du protocole RTS original tout en offrant une interface utilisateur simplifiée et entièrement repensée. 
*Pour l'API brute, MQTT avancé ou le fonctionnement interne du protocole, la [documentation officielle de rstrouse](https://github.com/rstrouse/ESPSomfy-RTS/wiki) reste la référence.*

---

## 🗺️ Guide de Configuration

### 1. Matériel
<div style="border: 1px solid rgba(255, 255, 255, 0.15); border-radius: 8px; overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Préparez votre boîtier et connectez-le à votre environnement local</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/BOÎTIERS-LEBONCOIN">Boîtiers Leboncoin</a></b> : Guide d'aide et assistant d'auto-configuration pour votre boîtier prêt à l'emploi.</li>
          <li><b><a href="Composants">Composants & GPIO</a></b> : Liste du matériel requis et assignation des broches (DIY).</li>
          <li><b><a href="Contrôle-des-moteurs-avec-GPIO">Contrôle via GPIO</a></b> : Raccordement de boutons et commandes physiques.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>


### 2. Premier Démarrage
<div style="border: 1px solid rgba(255, 255, 255, 0.15); border-radius: 8px; overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Préparez votre boîtier et connectez-le à votre environnement local</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="Contrôle-des-moteurs-avec-GPIO">Contrôle via GPIO</a></b> : Raccordement de boutons et commandes physiques.</li>
          <li><b><a href="Configurer-le-Réseau">Configurer le Réseau</a></b> : Procédure pour connecter votre module en Wi-Fi ou Ethernet.</li>
          <li><b><a href="Configurer-le-Système">Configurer le Système</a></b> : Options générales, <a href="Configurer-le-Système#sécurité">Sécurité</a> et <a href="Configurer-le-Système#firmware">Firmware</a>.</li>
          <li><b><a href="Configurer-la-Radio">Configurer la Radio</a></b> : Ajustement fin de la puce CC1101 et <a href="Configurer-la-Radio#journaux-logs">Logs</a>.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

### 3. Gestion Somfy RTS
<div style="border: 1px solid rgba(255, 255, 255, 0.15); border-radius: 8px; overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(163, 113, 247, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Créez votre installation virtuelle et jumelez vos moteurs</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="Pièces-(Rooms)">Pièces (Rooms)</a></b> : Organiser et découper votre maison par zones.</li>
          <li><b><a href="EQUIPEMENTS">Équipements</a></b> : Ajouter vos volets ou stores et gérer l'<b><a href="/xkain/ESPSomfy-RTS/wiki/VOLETS-(Shades)#2-appairage-volet-pairing">Appairage</a></b>, les <b><a href="/xkain/ESPSomfy-RTS/wiki/VOLETS-(Shades)#3-liaison-de-télécommande-link-remote">Télécommandes</a></b> ou les <b><a href="/xkain/ESPSomfy-RTS/wiki/VOLETS-(Shades)#5-définir-code-rolling-code">Rolling Codes</a></b>.</li>
          <li><b><a href="GROUPES-(Groups)">Groupes</a></b> & <b><a href="RÉPÉTEUR-(Repeaters)">Répéteurs</a></b> : Centraliser vos commandes et étendre la portée du signal radio.</li>
          <li><b><a href="TÉLÉCOMMANDE VIRTUELLE--\(-Virtual-Remote-\)">Télécommande Virtuelle</a></b> : Simuler un émetteur physique depuis l'interface.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 4. Domotique & Intégrations
<div style="border: 1px solid rgba(255, 255, 255, 0.15); border-radius: 8px; overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(46, 160, 67, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Connectez vos volets à vos serveurs et applications externes</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="Intégrations">Options d'intégrations</a></b> : Vue d'ensemble des protocoles disponibles.</li>
          <li><b><a href="Intégrations#mqtt">Protocole MQTT</a></b> : Paramétrage du broker pour vos serveurs tiers.</li>
          <li><b><a href="Intégrations#home-assistant">Home Assistant</a></b> : Configuration du lien natif et remontée automatique.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>
---

## Maintenance & Reset
* 🔄 **[Mise à jour 2.6.0](/xkain/ESPSomfy-RTS/wiki/Mise-à-jour-2.6.0)** : Installation de la préversion
* ⚠️ **[Factory Reset](/xkain/ESPSomfy-RTS/wiki/Factory-Reset)** 

---

