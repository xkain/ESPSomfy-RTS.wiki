
## Configurez votre adaptateur réseau

Vous devez d'abord indiquer si vous utilisez un adaptateur Ethernet câblé ou un WiFi. Si vous avez construit votre périphérique ESPsomfy-RTS à partir d'un module ESP32 qui dispose d'un port Ethernet RJ45 câblé et ne l'a pas connecté à votre réseau local, branchez-le maintenant. De toute façon, choisissez la section suivante pour vous connecter à votre réseau.

#### Utiliser une connexion WiFi

Appuyez sur le bouton `CHERCHER RÉSEAU WI-FI` pour comme son nom l'indique rechercher les réseaux WiFi disponibles. Lorsque la liste apparait, sélectionnez votre réseau WiFi, il vous suffira de mettre le mot de passe de votre wifi.<br> 
Si vous utilisez un SSID caché, arrêtez-le. si votre SSID n'est pas répertorié, vous pouvez le taper dans le champ `SSID du réseau` et entrer votre mot de passe.
Une fois que vous avez entré les informations, vous pouvez cliquer sur le bouton `ENREGISTRER`.

<img width="1600" alt="Capture d’écran 2026-05-21 à 15 19 34" src="https://github.com/user-attachments/assets/baf32266-3e04-4b60-88b9-42fe3471edb8" />


ESPSomfy-RTS ne se connectera pas à votre réseau WiFi tant que vous n'êtes pas déconnecté du point d'accès dédié auquel vous êtes actuellement connecté. Donc, pour permettre à ESPsomfy-RTS de se connecter à votre réseau local, déconnectez votre ordinateur du réseau ESPsomfyRTS Wifi et/ou redemarrer ESPSomfy-RTS.


#### Utilisation d'un SSID caché

Si votre réseau Wi-Fi ne diffuse pas son nom publiquement, cochez la case **"Utiliser le SSID caché"**. 

> [!TIP]
> **Note sur la sécurité :** L'utilisation d'un SSID caché n'augmente pas réellement la sécurité de votre réseau. Au contraire, cela force vos appareils à "chercher" activement le réseau, ce qui peut les rendre plus identifiables de l'extérieur. Si vous recherchez une sécurité accrue, privilégiez un mot de passe complexe et un chiffrement robuste (WPA2/WPA3).

##### Inconvénients et limitations
L'utilisation d'un SSID caché entraîne deux contraintes majeures pour l'ESP32 :

1. **Sélection du signal :** ESPSomfy-RTS ne pourra pas scanner le point d'accès (AP) le plus puissant. L'appareil se connectera au premier point d'accès qui répondra à sa requête. 
2. **Gestion du redémarrage :** En cas de redémarrage complet de votre réseau, l'appareil risque de se lier au premier point d'accès disponible (souvent votre routeur principal), même si celui-ci est plus éloigné et offre un signal plus faible qu'un répéteur situé à proximité.
3. **Itinérance (Roaming) :** L'itinérance fluide ("Seamless Roaming") entre plusieurs bornes Wi-Fi n'est pas prise en charge lorsque le SSID est masqué.

**Recommandation :** Pour une stabilité optimale, il est préférable de laisser votre SSID visible.

#### Itinérance (Roaming)

À partir de la version `v2.4.1`, ESPSomfy-RTS prend en charge l'itinérance entre les différents points d'accès d'un **réseau maillé (Mesh)**. 

Bien que l'ESP32 ne dispose pas d'une configuration "Double WAN", il est capable de basculer d'une borne à l'autre sans désactiver la radio Wi-Fi. ESPSomfy-RTS analyse en permanence l'environnement et se reconnectera automatiquement au point d'accès offrant le signal le plus puissant.

#### Fonctionnement technique
* **Scan passif :** La détection des bornes environnantes s'effectue en arrière-plan sans interruption de la connectivité Wi-Fi.
* **Seuil de basculement :** Pour éviter les déconnexions intempestives (effet de "ping-pong" entre deux bornes), le système ne changera de point d'accès que si :
    1. La connexion actuelle est totalement perdue.
    2. **OU** si une autre borne offre un signal supérieur d'au moins **10 dBm** par rapport à la connexion existante.

#### Quand désactiver l'itinérance ?
Par défaut, l'itinérance est **activée** pour garantir la meilleure stabilité possible. Vous devriez cependant décocher la case **"Activer l'itinérance"** dans les cas suivants :
* Votre installation ne comporte qu'un seul routeur/point d'accès.
* Votre routeur n'utilise pas de technologie Mesh.
* Vous utilisez une fonction de "liaison AP" (AP Binding) sur votre routeur pour forcer l'appareil sur une borne spécifique.

> [!TIP]
> Si vous constatez des déconnexions fréquentes alors que votre boîtier est fixe, essayez de désactiver le Roaming pour stabiliser la connexion sur une seule borne.

### Utilisation de l'Ethernet (Câblé)

Si votre appareil dispose d'un port Ethernet physique, cochez la case **"Connexion Ethernet"**. Cela affichera les options de configuration du matériel (PHY) spécifique à votre puce Ethernet.

> [!CAUTION]
> **Attention aux réglages :** De nombreuses cartes ESP32 ne possèdent pas de protection entre le microcontrôleur et la puce Ethernet. Des paramètres incorrects (mauvaise affectation des broches) peuvent **endommager physiquement** le matériel. Prenez le temps de vérifier vos réglages avant de sauvegarder.
 
#### Configuration du matériel
* **Type de carte :** Sélectionnez votre modèle dans le menu déroulant. La plupart des cartes Ethernet du marché y sont répertoriées.
  > **Pour les possesseurs de mon boîtier Ethernet & Wi-fi:** Choisir le type de carte : `WT32-ETH01 - Wireless Tag`
* **Configuration manuelle :** Si votre carte n'apparaît pas dans la liste, consultez sa documentation technique pour saisir manuellement les paramètres GPIO. 
* **Vérification :** Même si votre carte est listée, assurez-vous que le fabricant n'a pas modifié la révision du matériel (brochage différent). Une fenêtre de confirmation apparaîtra lors de l'enregistrement pour valider vos choix.

#### Repli vers le Wi-Fi (Fallback to Wireless)
ESPSomfy-RTS permet de basculer automatiquement sur le réseau Wi-Fi si le câble Ethernet est débranché ou si la connexion filaire échoue.

* **Ordre de configuration :** Pour utiliser cette fonction, vous devez d'abord configurer et valider l'adaptateur Wi-Fi, puis configurer l'adaptateur Ethernet.
* **Gestion des ressources :** Afin de ne pas surcharger le processeur de l'ESP32, **un seul adaptateur est actif à la fois**. Le Wi-Fi et l'Ethernet ne fonctionneront pas simultanément.

> [!NOTE]
> Une fois connecté via Ethernet, l'interface affichera les informations de statut dans les paramètres réseau.

<img width="1600" alt="Capture d’écran 2026-05-21 à 16 47 38" src="https://github.com/user-attachments/assets/41b0b377-e56e-4433-bc3c-0e43b5546bda" />


#### Validation et enregistrement

Une fois que vous aurez cliqué sur le bouton `ENREGISTRER`, une fenêtre de confirmation apparaîtra. 

> [!IMPORTANT]
> **Prenez le temps nécessaire pour relire chaque paramètre.** Une erreur de configuration à cette étape peut empêcher la connexion ou endommager la puce PHY.

#### Procédure de validation :
1. **Vérification :** Relisez attentivement le récapitulatif affiché dans l'invite.
2. **Confirmation :** Cochez la case de confirmation certifiant que vos réglages sont corrects.
3. **Activation :** Une fois la case cochée, le bouton `ENREGISTRER` s'activera (il ne sera plus grisé).
4. **Validation :** Cliquez sur le bouton pour enregistrer définitivement la configuration et redémarrer l'interface réseau.

---

Une fois ces étapes validées, votre appareil tentera de se connecter via le câble. Vous pourrez suivre l'état de la connexion (Statut et Vitesse) directement sur le tableau de bord des paramètres réseau.

<img width="1600" alt="Copie d&#39;écran_20260521_175245" src="https://github.com/user-attachments/assets/8a170778-f229-4c4d-b836-60d4f3778af3" />

### Connexion au réseau local

Pour que **ESPSomfy-RTS** puisse rejoindre votre réseau domestique (Wi-Fi ou Ethernet), vous devez mettre fin à la session de configuration actuelle. L'appareil ne basculera pas tant qu'un utilisateur est encore connecté à son point d'accès temporaire.

#### Procédure de basculement :
1. **Déconnexion :** Déconnectez votre ordinateur ou smartphone du réseau Wi-Fi `ESPSomfyRTS`.
2. **Redémarrage automatique :** Une fois qu'il ne détecte plus de connexion active sur son propre point d'accès, le boîtier redémarre automatiquement pour tenter de rejoindre votre réseau local avec les identifiants saisis.
3. **Changement d'adresse :** L'adresse temporaire `192.168.4.1` ne sera plus accessible. Votre routeur (Box internet) va maintenant lui attribuer une nouvelle adresse IP interne.

#### Comment retrouver votre appareil ?
Une fois le redémarrage terminé, vous pouvez accéder à l'interface de plusieurs manières :

* **Via le nom d'hôte (Recommandé) :** * Sur **Apple (iOS/Mac) et Linux**, tapez : `http://<nom-d-hote>.local`
  * Sur **Windows**, si vous avez activé l'option **SSDP/uPnP**, tapez simplement : `http://<nom-d-hote>`
* **Via l'adresse IP :** Si le nom d'hôte ne fonctionne pas immédiatement (les services DNS mettant parfois quelques minutes à se propager), connectez-vous à l'interface de votre routeur/box pour identifier l'adresse IP attribuée à l'appareil.

> [!TIP]
> **En cas de difficulté de connexion :**
> * Si vous ne retrouvez pas l'appareil sur votre réseau après 2 minutes, vérifiez que vous n'avez pas fait d'erreur de frappe dans le mot de passe Wi-Fi. 
> * En cas d'échec de connexion prolongé, le boîtier réactivera automatiquement son propre réseau `ESPSomfyRTS` pour vous permettre de corriger la configuration.
> * **Hard Reset :** Si l'appareil reste totalement inaccessible malgré vos tentatives, une procédure de réinitialisation (Hard Reset) est possible. Les détails de cette procédure sont indiqués dans la section [Dépannage & Reset](./Depannage-Reset) à la fin de cette documentation.

### Gestion de l'adresse IP (DHCP vs Statique)

Par défaut, **ESPSomfy-RTS** utilise le protocole **DHCP** de votre routeur pour obtenir automatiquement une adresse IP. 

#### La recommandation : La réservation DHCP
Il est fortement conseillé de laisser votre routeur faire son travail. Pour garantir que votre boîtier conserve toujours la même adresse (utile pour Home Assistant ou vos favoris navigateurs), la méthode la plus fiable est de créer une **adresse IP fixe** (Static Lease) directement dans les paramètres de votre routeur/Box.

* **Pourquoi ?** Cela évite les conflits d'adresses sur votre réseau et garantit une stabilité maximale, même si le service mDNS (`.local`) rencontre des latences de propagation.

#### Configuration d'une IP Statique (Utilisateurs avancés)
Si vous préférez gérer manuellement l'adressage de vos périphériques ("Old School"), vous pouvez configurer une IP fixe directement dans l'interface :
1.  Naviguez vers **Réseau** -> **DHCP / IP Statique**.
2.  Désactiver le switch **"Obtenir automatiquement une adresse IP (DHCP)"**.
3.  Saisissez l'adresse IP souhaitée, le masque de sous-réseau, la passerelle et le DNS.

> [!CAUTION]
> **Attention :** Si vous ne maîtrisez pas ces paramètres (notamment la plage d'adresses de votre sous-réseau), ne modifiez pas ces réglages. Une erreur ici rendra l'appareil invisible sur votre réseau. Dans le doute, restez en DHCP et effectuez une réservation sur votre routeur.

---

Une fois ces réglages terminés, cliquez sur le bouton `ENREGISTRER` pour finaliser la configuration réseau.

<img width="1600" alt="Capture d’écran 2026-05-21 à 18 01 13" src="https://github.com/user-attachments/assets/0cd70e4c-0d45-46a8-933f-592c055dbac0" />
