## À qui s'adresse cette page ?

**Utilisateurs ciblés :** Cette page d'aide et l'utilitaire associé s'adressent **exclusivement** aux personnes ayant acheté l'un de [mes boîtiers](https://www.leboncoin.fr/profile/77a39e2a-ddb5-44c8-828a-954652c46ee7) pré-assemblés sur Leboncoin. 

> [!NOTE]
> Les boîtiers étant exclusivement vendus en France, toutes les références à la vente du matériel et à l'utilitaire de préconfiguration ne sont visibles dans l'interface ESPSomfy-RTS que si celle-ci est configurée en **Français**. Si vous utilisez une autre langue, ces éléments n'apparaîtront pas afin de ne pas surcharger inutilement l'interface pour les personnes non concernées.

## 📦 Spécifications du Matériel

<table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden; table-layout: fixed;">
  <tr>
    <td style="width: 50%; vertical-align: bottom; padding-right: 15px; border-style: hidden;">
      <h3>Édition Wi-Fi</h3>
    </td>
    <td style="width: 50%; vertical-align: bottom; padding-left: 15px; border-style: hidden;">
      <h3>Édition Ethernet & Wi-Fi <small style="font-size: 0.7em; opacity: 0.6;">(En développement)</small></h3>
    </td>
  </tr>
  <tr>
    <td style="vertical-align: top; padding-right: 15px; border-style: hidden; padding-top: 10px;">
      <img width="100%" alt="Boîtier Édition Wi-Fi" src="https://github.com/user-attachments/assets/09564622-8128-46de-9957-2310bc14ab70" style="max-width: 500px; border-radius: 8px; display: block;" />
    </td>
    <td style="vertical-align: top; padding-left: 15px; border-style: hidden; padding-top: 10px;">
      <img width="100%" alt="Boîtier Édition Ethernet" src="https://github.com/user-attachments/assets/05727baa-7245-4067-a876-978e53891212" style="max-width: 500px; border-radius: 8px; display: block;" />
    </td>
  </tr>
  <tr>
    <td style="vertical-align: top; padding-right: 15px; border-style: hidden; padding-top: 15px;">
      <ul>
        <li>ESP32 D1 Mini</li>
        <li>E07-M1101D-SMA (CC1101)</li>
        <li>Antenne 3dBi (amovible)</li>
        <li>PCB développé sur mesure</li>
        <li>🔧 Assignation GPIO : <a href="https://github.com/xkain/ESPSomfy-RTS/wiki/Composants#esp32-d1-mini">Voir détails</a></li>
        <li>💾 <b>Flash ultra-simple :</b> Se branche et se flashe directement en USB-C sans manipulation requise.</li>
      </ul>
    </td>
    <td style="vertical-align: top; padding-left: 15px; border-style: hidden; padding-top: 15px;">
      <ul>
        <li>ESP32 WT32-ETH01</li>
        <li>E07-M1101D-SMA (CC1101)</li>
        <li>CH340N SOP8 (USB vers TTL intégré)</li>
        <li>Antenne 3dBi (amovible)</li>
        <li>PCB développé sur mesure</li>
        <li>🔧 Assignation GPIO : <a href="https://github.com/xkain/ESPSomfy-RTS/wiki/Composants#wt32-eth01">Voir détails</a></li>
        <li>💾 <b>Flash matériel :</b> Équipé d'un bouton-poussoir discret en face inférieure pour basculer en mode flash au branchement USB-C.</li>
      </ul>
    </td>
  </tr>
</table>

> [!NOTE]
> Utilisez de **préférence** un chargeur de téléphone standard pour l’alimentation (évitez les chargeurs de moins de 1A). Vous pouvez également le brancher sur n’importe quel appareil disposant d’un port USB (ex : Box / TV / PC).


## 🛠️ L'Assistant de Configuration Automatique

### À quoi sert cet utilitaire ?
Par défaut, le firmware d'origine prévoit des réglages universels. Les boîtiers que je vous envoie sont **déjà entièrement préconfigurés et testés** avant expédition. Vous n'avez donc strictement rien à faire lors du premier branchement.

Cependant, cet utilitaire devient indispensable dans deux situations :
1. Après une mise à jour si, par hasard, certains paramètres système ont été réinitialisés.
2. Après un [Factory Reset](https://github.com/xkain/ESPSomfy-RTS/wiki/Factory-Reset) (remise à zéro totale) de votre boîtier.

Dans le cas d'un Factory Reset complet, votre matériel repasse avec les configurations d'usine par défaut (interface en anglais, fuseau horaire Etc/UTC, broches GPIO de la radio non configurées). L'assistant applique alors tous les réglages régionaux (langue française, heure Europe/Paris), injecte la configuration matérielle exacte de votre boîtier (assignation des GPIO pour le module CC1101) et active le module radio.

### Comment l'utiliser ?
L'opération est d'une simplicité enfantine : il vous suffit de cliquer sur le bouton **DÉMARRER**. L'assistant valide chaque étape, enregistre les paramètres en tâche de fond, puis recharge automatiquement la page. ESPSomfy-RTS est maintenant préconfiguré pour votre boîtier !

> [!NOTE]
> La future version v2.5.3 ajoutera une étape de sélection entre les deux types de boîtiers avant de pouvoir cliquer sur le bouton **DÉMARRER**.

<img width="977" height="752" alt="Copie d'écran_20260520_114118" src="https://github.com/user-attachments/assets/2dfcef72-81fa-4f63-9a83-c6798f5bdec4" />
---

## 📍 Où trouver l'assistant ?

Pour vous faciliter l'accès, l'utilitaire est disponible à deux endroits différents dans l'interface :

### 1. Directement sur la page d'accueil
Tout en bas de la page d'accueil (uniquement visible lorsqu'aucune pièce, aucun équipement et aucun groupe n'ont encore été créés), un encadré vous invite à ouvrir l'utilitaire si vous possédez l'un de mes boîtiers.

<img width="1400" alt="Capture d’écran 2026-05-20 à 11 44 23" src="https://github.com/user-attachments/assets/7fe875d2-5952-4a57-96ab-08cc80ce68a7" />

### 2. Dans l'onglet **Options**
Si votre tableau de bord est déjà configuré, pas de panique : vous trouverez également un bouton dédié et très explicite dans l'onglet **Options** pour lancer l'utilitaire à tout moment.

<img width="977" alt="Copie d'écran_20260520_114143" src="https://github.com/user-attachments/assets/d22776aa-5cfd-4e88-8bd1-9d20b7387819" />

---

## Un grand merci pour votre soutien !

Avant toute chose, je tenais à vous remercier d'avoir acheté l'un de mes boîtiers sur Leboncoin. En faisant ce choix, **vous soutenez directement mon travail de développement**. 

C'est grâce à votre confiance et à votre contribution que je peux passer du temps à faire avancer ce projet open-source. **Merci à vous !**