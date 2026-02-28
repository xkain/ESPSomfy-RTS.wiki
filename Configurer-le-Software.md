# Connexion de réseau initiale

Lorsque le logiciel est connecté pour la première fois, il démarre son propre réseau Wifi `ESPSomfyRTS` en mode Point d'accès (AP). Vous devrez vous connecter à ce réseau afin de pouvoir configurer ESPSomfy-RTS pour vous connecter à votre réseau. 

1. ouvrez vos réseaux WiFi et connectez-vous au réseau non sécurisé nommé `ESPSomfyRTS`. 
2. Une fois connecté, naviguez vers http://192.168.4.1 , la page d'accueil apparaîtra.
3. sélectionnez la section `Réseau`.

> [!IMPORTANT]
> Ne vous inquiétez pas si le statut indique `Désactivé` pour la radio à ce stade. Elle ne sera activée qu'après la validation des broches (GPIO) dans une étape ultérieure. L'objectif immédiat est d'établir la connexion à votre réseau local.

> [!NOTE]
> Si vous utilisez un boîtier pré-assemblé [xkain], la radio est déjà activée et les GPIO sont préconfigurés.

# Définir les options du système initial

Lors de la première configuration, vous devez définir les paramètres de base pour adapter l'appareil à vos besoins.

### Paramètres régionaux et apparence
* **Identification** : Donnez un nom unique à votre appareil (Nom d'hôte). Si vous possédez plusieurs boîtiers, assurez-vous que chaque nom soit différent.
* **Fuseau horaire** : Configurez votre zone géographique pour synchroniser l'heure. Vous pouvez également spécifier votre propre serveur NTP si nécessaire.
* **Langue** : Depuis la version `v2.5.0`, l'interface est disponible en **Français**, Anglais et Allemand.
* **Personnalisation graphique** : Vous pouvez choisir entre le **Mode Sombre**, **Mode Clair**, ou laisser le navigateur décider automatiquement. La couleur d'accentuation de l'interface est également personnalisable.

### Connectivité avancée et mises à jour
* **uPnP (SSDP)** : Si cette option est activée, votre appareil apparaîtra automatiquement dans les périphériques réseau de systèmes comme Microsoft Windows.
* **Mises à jour logicielles** : ESPSomfy-RTS peut vérifier automatiquement sur GitHub si une nouvelle version est disponible. Une alerte s'affichera dans l'interface web (et dans Home Assistant si l'intégration est installée).
<p align="center">
  <img  alt="Capture d’écran de l'interface de configuration" src="https://github.com/user-attachments/assets/6f18750a-54ba-4a5c-96ea-893b2f3c6233" />
</p>

Une fois vos informations saisies, cliquez sur le bouton **Sauvegarder** pour appliquer les modifications.