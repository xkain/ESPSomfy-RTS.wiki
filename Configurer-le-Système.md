# Définir les options du système

Cette page détaille chaque option présente dans le premier onglet de configuration. Pour garantir la prise en compte de vos réglages, suivez l'ordre d'affichage de l'interface.

---

### Paramètres globaux
* **Nom d'hôte** : Donnez un nom unique à votre appareil (ex: `espsomfy-salon`). Si vous possédez plusieurs boîtiers sur le même réseau, chaque nom doit être différent pour éviter les conflits DNS.
* **Fuseau horaire** : Configurez votre zone géographique. C'est ce paramètre qui détermine l'heure locale pour vos automatisations.
* **Langue** : (Depuis la v2.5.0) Choisissez votre langue d'interface parmi le **Français**, l'Anglais ou l'Allemand.
* **Serveur NTP** : Permet la synchronisation automatique de l'heure via Internet. Par défaut, l'appareil utilise `pool.ntp.org`, mais vous pouvez spécifier votre propre serveur local si nécessaire.

### Connectivité et Mises à jour
* **uPnP (SSDP)** : Si cette option est activée, votre appareil apparaîtra automatiquement dans les périphériques réseau de systèmes comme Microsoft Windows (Explorateur de fichiers > Réseau).
* **Mises à jour logicielles** : ESPSomfy-RTS vérifie périodiquement sur GitHub si une nouvelle version est disponible. Une alerte s'affichera dans l'interface web et dans Home Assistant.

### Personnalisation graphique (v2.5.0+)
* **Mode d'affichage** : 
    * **Mode Sombre / Mode Clair** : Force l'apparence de l'interface.
    * **Auto** : Laisse votre navigateur ou système d'exploitation choisir suivant vos préférences globales.
* **Couleur d'accentuation** : Personnalisez la couleur des boutons et des menus. 

> [!IMPORTANT]
> **Sauvegarde de la couleur :** N'oubliez pas de cliquer sur le bouton **Sauvegarder** en bas de page, sinon la couleur reviendra à celle par défaut lors du prochain chargement.

<p align="center">
  <img alt="Capture d'écran de l'interface des options" src="https://github.com/user-attachments/assets/0454bdc0-f4b1-4a99-a651-57782c399789" />
</p>

> [!IMPORTANT]
> **Sauvegarde :** Une fois que vous avez passé en revue toutes les options de haut en bas, cliquez sur le bouton **Sauvegarder** pour enregistrer définitivement vos modifications en mémoire.

---
# Définir les options de sécurité

Cette section vous permet de protéger l'accès à votre interface ESPSomfy-RTS afin d'éviter toute manipulation non autorisée de vos volets ou de la configuration.

---

### Méthodes d'authentification
* **Type de sécurité** : 
    * **Aucun** : L'interface est libre d'accès pour toute personne connectée à votre réseau local.
    * **Code PIN** : Un code à 4 chiffres vous sera demandé à chaque ouverture de l'interface.
    * **Mot de passe** : Une authentification complète (Nom d'utilisateur + Mot de passe) sera requise pour accéder au système.

### Restriction d'accès
* **Configuration sécurisée uniquement** : Si cette option est activée, l'accès aux commandes de vos volets reste libre, mais toute modification des paramètres (réseau, radio, GPIO) nécessitera une authentification selon la méthode choisie ci-dessus.


<p align="center">
  <img alt="Interface des options de sécurité" src="https://github.com/user-attachments/assets/766e138d-0228-48a1-8975-54a9028f6904" />
</p>


> [!IMPORTANT]
> **Validation :** Cliquez sur le bouton **Sauvegarder sécurité** pour enregistrer vos modifications. Un message de confirmation (popup) s'affichera pour valider la mise en place de la protection.

---

# Informations Système & Mises à jour

Cet onglet vous permet de surveiller l'état de santé de votre ESP32, de gérer les mises à jour et de consulter les crédits du projet.


### État du Matériel (Hardware)
Cette section affiche les ressources en temps réel de votre microcontrôleur :
* **Puce & Processeur** : Modèle d'ESP32 et fréquence de fonctionnement (généralement Dual-Core @ 240 MHz).
* **Mémoire Vive (RAM)** : Affiche la mémoire disponible. 
    * *Niveau Min / Bloc Max* : Informations techniques sur la fragmentation pour diagnostiquer la stabilité.
* **Stockage Fichiers** : Espace occupé par le système de fichiers interne (interface web, icônes, configs).

---

### Gestion des Mises à jour
L'interface vous informe en temps réel de l'état du système via un bandeau de statut coloré.

#### Mise à jour via GitHub
Permet de lancer la mise à jour automatique (Firmware + Application) directement depuis le dépôt **xkain**. Un popup s'affichera pour vous permettre de choisir la version souhaitée.
<p align="center">
  <img width="500" alt="Interface mise à jour GitHub" src="https://github.com/user-attachments/assets/829cf447-71cf-49fe-b403-20e76fb86c83" />
</p>

#### Mise à jour locale (Firmware)
Permet de flasher manuellement le fichier cœur du système (`.bin`). Affiche votre version actuelle. Un popup vous invitera à sélectionner le fichier sur votre ordinateur.
<p align="center">
  <img width="500" alt="Interface mise à jour locale" src="https://github.com/user-attachments/assets/4deacffb-b701-4f2f-972c-8ad5a6e1225b" />
</p>

#### Mise à jour Application
Permet de mettre à jour uniquement l'interface web (UI) sans toucher au micrologiciel. Idéal pour les corrections graphiques rapides. Un popup s'affichera pour choisir le fichier.

**Vider le cache** : Action indispensable après une mise à jour pour (par exemple) forcer le navigateur à charger la nouvelle interface et éviter les bugs d'affichage, si par cas ça persiste... vider le cache du navigateur

---

### Informations & Crédits
* **Mainteneur du projet** : Lien vers le profil de **xkain**, développeur de cette version.
* **Documentation** : Lien direct vers ce guide de configuration.
* **Crédits Spéciaux** : Hommage à **rstrouse**, créateur du moteur original ESPSomfy-RTS.

<p align="center">
  <img alt="Interface complète de l'onglet Firmware" src="https://github.com/user-attachments/assets/71c5ec20-4286-4e58-941d-d2e85086d133" width="800" />
</p>

> [!IMPORTANT]
> **Outils de sauvegarde et restauration :**
> * **Sauvegarder** : Ce bouton génère un fichier contenant l'intégralité de votre configuration actuelle. Conservez précieusement ce fichier sur votre ordinateur.
> * **Restaurer** : En cliquant sur ce bouton, une fenêtre (popup) s'affichera pour vous permettre de sélectionner votre fichier de sauvegarde. Vous pourrez alors choisir précisément quels éléments vous souhaitez restaurer (réseau, MQTT, Volets, etc.).

<img width="500"  alt="Copie d&#39;écran_20260301_003545" src="https://github.com/user-attachments/assets/3efdb926-e488-4f61-baa8-4f71de456f61" />

