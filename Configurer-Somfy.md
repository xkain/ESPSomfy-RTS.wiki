# Pièces (Rooms)

L'onglet **Pièces** est l'outil d'organisation principal de l'ESPSomfy-RTS. Il vous permet de segmenter vos moteurs par zones ou thématiques pour une navigation fluide.

<p align="center">
  <img alt="Capture d’écran interface pièces" src="https://github.com/user-attachments/assets/91412ef1-b0eb-49c8-8e38-4cb1d40bca42" />
</p>


### Pourquoi organiser votre installation ?

Si vous possédez de nombreux volets, l'affichage sur une seule page peut vite devenir confus. Créer des pièces offre plusieurs avantages :

* **Clarté de l'interface** : Sur l'écran d'accueil, une barre de sélection des pièces apparaît. En choisissant "Cuisine", seuls les volets de cette zone s'afficheront.
* **Optimisation des noms** : Les noms des moteurs sont limités à **20 caractères**. 
  * *Exemple* : En assignant un moteur à la pièce `Cuisine`, vous pouvez simplement le nommer `Gauche` au lieu de `Volet Cuisine Gauche`.
* **Filtrage intelligent** : Les groupes (commandes centralisées) peuvent également être assignés à des pièces spécifiques pour simplifier la gestion.

### Caractéristiques techniques

* **Capacité** : Vous pouvez créer jusqu'à **14 pièces**.
* **Gestion de l'accueil** : Tous les volets non assignés à une pièce spécifique sont regroupés par défaut dans la pièce principale nommée **Accueil**.
* **Flexibilité** : Chaque nom de pièce dispose de son propre quota de **20 caractères**.


### Comment configurer vos pièces ?

1. Rendez-vous dans l'onglet **Somfy** > **Pièces**.

   <img width="800" alt="Onglet Pièces" src="https://github.com/user-attachments/assets/ed6a837e-cd55-4bfc-972a-8fad8967783b" />

2. Cliquez sur le bouton **AJOUTER PIÈCE**, entrez le nom souhaité, puis validez en cliquant à nouveau sur **AJOUTER PIÈCE**.

   <img width="800" alt="Ajout de pièce" src="https://github.com/user-attachments/assets/da46bf06-8d25-4cde-88c1-a50ad4088e1b" />

3. Une fois créées, ces pièces seront disponibles dans les menus déroulants lors de la configuration de vos **Volets** ou de vos **Groupes**.


> [!NOTE]
> Une fois la pièce créée, le bouton **AJOUTER PIÈCE** devient **SAUVEGARDER PIÈCE**. Cela vous permet de modifier le nom à tout moment. Une fois l'édition terminée, votre nouvelle pièce apparaît dans la liste.

> [!TIP]
> **Astuce d'organisation :** Vous pouvez réorganiser l'ordre d'affichage de vos pièces très facilement grâce à un système de **Glisser/Déposer** directement dans la liste.


---


# VOLETS (Shades)


Commencez par cliquer sur le Bouton **AJOUTER VOLET** cela vous permettra d'accéder à la page de création d'une "identité numérique" pour votre appareil. Pour que le système fonctionne parfaitement et reste synchronisé avec vos télécommandes physiques, il a besoin de connaître les caractéristiques techniques de votre moteur (Nom, Type, temps de course, type de protocole, etc.).

<img alt="Capture d’écran 2026-03-02 à 17 24 54" src="https://github.com/user-attachments/assets/b7da6631-d9d1-4075-865f-e40767ec568e" />


### Caractéristiques Techniques
* **Capacité** : ESPSomfy-RTS peut gérer jusqu'à **30 moteurs**.
* **Adresse Radio** : Un identifiant unique (24-bit). L'appareil en génère un par défaut (basé sur l'adresse MAC). **Ne le changez pas après l'appairage.**
* **Temps de course (Timing)** : Le temps en millisecondes (1s = 1000ms) pour faire un trajet complet.
* **Télécommande liée (Linke Remote)** : Télécommande physique déjà existante que l'ESPSomfy-RTS doit surveiller pour rester synchronisé.
* **Capteur** : Si votre appareil dispose de capteur solaire par exemple, vous pourrez l'activer ici.


## Configuration d'un Volet (Détails)

Chaque volet possède des paramètres spécifiques qui permettent d'ajuster sa précision et son comportement radio. Voici la description détaillée de chaque champ:


### Identification et Type
* **Nom** : Identifiant du volet (ex: *Salon*). Limité à **20 caractères**. Vous pouvez utiliser n'importe quel caractère imprimable.
* **Pièce** : Permet d'assigner le volet à une zone (par défaut : **Accueil**).
* **Type** : Définit l'icône et les boutons de contrôle. Le type identifie aussi les fonctions disponibles (ex: seuls les stores ont une gestion d'inclinaison/Tilt).


   Le choix du type détermine l'icône affichée ainsi que les contrôles disponibles sur l'interface.

   | Icône | Nom | Description | Fonctions |
   | :---: | :--- | :--- | :--- |
   | ![Roller Shade](https://github.com/user-attachments/assets/cfe3c9dc-bcd2-41dd-8424-da4806c34011) | **Store enrouleur** | Toile pleine qui s'élève ou s'abaisse via un tube rotatif supérieur. | Haut, Bas, My |
   | ![Shutter](https://github.com/user-attachments/assets/d8a43f3e-0083-47ba-be9f-1329e71ac5a6) | **Volet roulant** | Tablier composé de lames articulées s'enroulant dans un coffre. | Haut, Bas, My, Soleil |
   | ![Blind](https://github.com/user-attachments/assets/18c205d2-261b-48bd-91fe-1884e45ce93f) | **Store Vénitien** | Lames reliées par des cordons. Inclut souvent un mécanisme d'inclinaison (Tilt). | Haut, Bas, My, Tilt, Soleil |
   | ![Drapery Left](https://github.com/user-attachments/assets/aba77bcb-0dac-448a-98fe-82035af283fd) | **Rideau (Gauche)** | Tringle coulissante qui s'ouvre de la droite vers la gauche (fixé à gauche). | Haut, Bas, My, Soleil |
   | ![Drapery Right](https://github.com/user-attachments/assets/d13eaea2-0ca1-4a8a-b554-800fe0d887ea) | **Rideau (Droite)** | Tringle coulissante qui s'ouvre de la gauche vers la droite (fixé à droite). | Haut, Bas, My, Soleil |
   | ![Drapery Center](https://github.com/user-attachments/assets/87567977-fd45-4cbf-a441-b8df6a6d735c) | **Rideau (Central)** | Rideau à deux panneaux s'ouvrant depuis le centre vers les côtés. | Haut, Bas, My, Soleil |
   | ![Awning](https://github.com/user-attachments/assets/c242cc14-d57c-4d1b-87c9-948f6bbce7fe) | **Store banne** | Mécanisme horizontal qui se déploie pour couvrir une zone (terrasse). | Haut, Bas, My, Soleil |
   | ![Garage 1](https://github.com/user-attachments/assets/c264f57a-4377-40fc-abbd-7f61b7961cc1) | **Garage (1 bouton)** | Moteur avec une seule fonction cyclique (Toggle). **Note :** privilégiez la version 3 boutons si possible. | Cycle, Lumière |
   | ![Garage 3](https://github.com/user-attachments/assets/c264f57a-4377-40fc-abbd-7f61b7961cc1) | **Garage (3 boutons)** | Porte de garage utilisant des commandes distinctes : Ouvrir, Fermer et Stop. | Haut, Bas, My, Lumière |
   | ![Dry Contact](https://github.com/user-attachments/assets/b6f6dc10-7a66-4c10-a734-b544cc4f2b42) | **Contact Sec** | Appareils RTS pilotant des relais simples (ON/OFF alterné). | Cycle |
   | ![Dry Contact 2](https://github.com/user-attachments/assets/b6f6dc10-7a66-4c10-a734-b544cc4f2b42) | **Contact Sec (2 boutons)** | Micro-récepteurs utilisant un bouton pour l'ouverture et l'autre pour la fermeture. | Haut, Bas |
   | ![Gate Left](https://github.com/user-attachments/assets/57b4b929-dcea-4e42-997c-de6f7e526441) | **Portail (Gauche)** | Contrôleur où Haut ouvre et Bas ferme. Vantail représenté à gauche. | Haut, Bas, My |
   | ![Gate Right](https://github.com/user-attachments/assets/ff351bc2-cd2b-4ee8-988e-6f2618e4813a) | **Portail (Droite)** | Contrôleur où Haut ouvre et Bas ferme. Vantail représenté à droite. | Haut, Bas, My |
   | ![Gate Center](https://github.com/user-attachments/assets/148a6d29-0e8f-48f9-ad72-cfbff06c2def) | **Portail (Double)** | Portail à deux battants s'ouvrant depuis le centre vers les côtés. | Haut, Bas, My |


   > **Conseil pour les portes de garage :** Même si votre télécommande physique n'a qu'un bouton, essayez le type **Garage (3-button)**. La plupart des moteurs récents gèrent nativement les ordres séparés, ce qui est beaucoup plus fiable pour l'automatisation.



* **Protocole** : Généralement **RTS** (56-bit). Vous avez néanmoins le choix d'utiliser `RTW`, `RTV`, `IO-Relay` ou `IO_Remote`.
    * **RTS** : Protocole standard.
    * **RTW** : Ce protocole est apparu en Europe sous la marque ASA Motors.
    * **RTV** : Variante du protocole où les moteurs sont marqués pour fonctionner à **433.92 MHz**.
    * _Pour **IO-Relay** et **IO_Remote** : Veuillez vous référer à la page [Contrôle des moteurs avec GPIO](https://github.com/xkain/ESPSomfy-RTS/wiki/Contr%C3%B4le-des-moteurs-avec-GPIO)._
      > _Si vous avez par exemple défini **RTW** lors que la configuration de la Radio alors **RTW** sera proposé par defaut._
* **Bits** : Vous pouvez choisir entre **56-bit** et **80-bit**. Les modèles à molette d'orientation (Tilt) utilisent souvent le **80-bit**, si vous avez défini **80-bit** lors que la configuration de la Radio alors **80-bit** sera proposé par defaut et vice-versa.
* **ID Télécommande (Adresse)** : Un identifiant unique de 24 bits. 
  * Par défaut, il est généré à partir de l'adresse MAC de votre ESP32.
  * **Important :** Cette adresse doit être **unique** pour chaque canal et chaque télécommande à portée du module. L'algorithme interne vérifie l'unicité parmi les volets déjà connus de l'ESPSomfy-RTS.
  * _**Note :** Ne modifiez jamais cet ID après avoir appairé le volet, sinon le moteur ne reconnaîtra plus les ordres._

---

### Visualisation

Cette partie vous permet d'observer le comportement du volet directement pendant sa configuration. Cela vous évite de multiplier les allers-retours avec la page d'accueil pour tester vos réglages.

<img alt="Copie d&#39;écran_20260302_113843" src="https://github.com/user-attachments/assets/c1a0d672-1e3f-4d70-9436-9fa52e873351" />


> [!NOTE]
> Tant que vous n'avez pas cliqué sur le bouton **AJOUTER VOLET** les boutons seront grisé et inactifs
> Vous devez cliquer sur le bouton **SAUVEGARDER VOLET** pour que la visualisation correspond à vos réglages.

---

### Temps de course et Inclinaison (Motor Timing)
Ces valeurs s'expriment en **millisecondes** (1s = 1000ms). C'est le secret d'une synchronisation parfaite.

* **Temps montée / descente (ms)** : Temps total pour une course complète. 
    * *Exemple :* 9,5 secondes s'inscrit `9500`.
    * *Conseil :* Prenez une minute pour chronométrer réellement chaque sens. Le poids du tablier rend souvent la montée plus lente que la descente. Un réglage précis garantit que l'interface reste toujours synchrone avec le volet.

* **Type d’inclinaison** : Cette option apparaît uniquement si le type choisi est **Store Vénitien**.
    * **Aucun** : Aucun mécanisme d'inclinaison n'existe sur le store.
    * **Moteur inclinaison** : Un moteur séparé est installé dans le mécanisme du store ; il utilise des pressions longues sur les boutons de la télécommande pour incliner les lames.
    * **Intégré** : Les mécanismes d'inclinaison intégrés utilisent un seul moteur pour l'inclinaison et la levée. Ces mécanismes inclinent les lames jusqu'à l'ouverture complète avant de lever le store, et les inclinent jusqu'à la fermeture complète avant de le baisser.
    * **Inclinaison seule** : Seul le temps d'inclinaison peut être contrôlé.
    * **Inclinaison Euro** : Pour les moteurs d'inclinaison gérant les pressions courtes et longues.

* **Pas (Step Size - 80-bit uniquement)** : Si vous avez un moteur 80-bit, un curseur supplémentaire apparaît pour régler le "pas" de la molette d'inclinaison. Il faudra expérimenter pour trouver le bon ratio entre la levée (lift) et l'inclinaison (tilt).

<p align="center">
  <img alt="Réglage Step Size" src="https://github.com/user-attachments/assets/53470159-e318-4c74-a079-af81021aa25e" />
</p>


---

### Options et Comportements Avancés

#### Capteur Solaire & Inversions
* **Capteur solaire** : Active la gestion du soleil pour les moteurs compatibles. Une icône "Soleil" apparaîtra sur l'écran d'accueil pour activer/désactiver la fonction.
  
    <img width="471" src="https://github.com/user-attachments/assets/e0496fcb-2e0f-4de7-aa2e-2103dced03bd" />
 
  
   _NOTE: Pour que cela fonctionne, un capteur physique doit être lié au moteur._

* **Capteur Lumière** : Cette option appaparait seulement si le type est **Garage**, Une icône "Ampoule" apparaîtra sur l'écran d'accueil pour activer/désactiver la fonction. 

   <img width="463" height="186" alt="Copie d&#39;écran_20260302_180334" src="https://github.com/user-attachments/assets/ed4c5cea-ee0b-422b-a204-35f459f5f56a" />

   _Note : Pour que cela fonctionne, un capteur physique doit être lié au moteur._

* **Commandes (Inverser)** : À utiliser si le volet descend quand vous appuyez sur "Monter". 
  > *Note :* Monter n'est pas descendre. Si c'est inversé, votre moteur est mal configuré et vous devriez normalement inverser le sens sur le moteur lui-même. Cette case vous permet toutefois d'enverser le comportement dans l'application.
* **Position (Inverser %)** : Par défaut, **100% = Fermé** (logique Somfy). Cochez cette case si vous tenez absolument à ce que 100% signifie "Ouvert".

#### Fiabilité et Fonctions Spéciales
* **Répéter commandes** : Par défaut, l'ordre est envoyé une fois, puis répété une fois. 
  > *Conseil :* Augmentez cette valeur (jusqu'à 4 max) pour les moteurs à batterie qui "s'endorment" et sont lents à se réveiller. Ne l'augmentez pas inutilement : l'ESP ne peut rien entendre quand il parle !
* **Favoris (Simuler)** : Si votre moteur ne supporte pas nativement l'enregistrement d'une position "MY", l'application simulera cet arrêt en calculant le temps de trajet nécessaire depuis n'importe quel point.

---


Une fois les réglages validés et le volet ajouté via le bouton **AJOUTER VOLET**, de nouvelles options apparaissent :

* **APPAIRER VOLET** : Lance la procédure pour lier numériquement l'ESP au moteur (le moteur doit être en mode "Prog").
* **DÉFINIR CODE** : Lance la procédure pour lier numériquement l'ESP au moteur (le moteur doit être en mode "Prog")
* **APPAIRER TÉLÉCOMMANDE** : Permet à l'ESPSomfy-RTS d'écouter vos télécommandes physiques existantes. Vous pouvez lier jusqu'à **5 canaux** par volet. Au-delà, l'auteur suggère avec humour de "simplifier votre vie car vous avez des télécommandes partout".

* **SAUVEGARDER VOLET** : Enregistre vos modifications.
<img width="873" height="218" alt="Copie d&#39;écran_20260302_205047" src="https://github.com/user-attachments/assets/0a8b13fb-3ede-4865-84ac-c86fde159fa0" />

### 💡 Conseils

> [!IMPORTANT]
> **Le secret de la précision :** Prenez une minute pour chronométrer réellement vos volets. Le poids du tablier fait que la montée est souvent plus lente que la descente. Si vous réglez ces temps précisément, votre interface sera toujours parfaitement synchronisée avec la réalité.

> [!TIP]
> **Moteurs "paresseux" (Batteries) :** Si un volet ne répond pas de temps en temps (notamment ceux sur batterie qui "s'endorment"), augmentez le réglage **Répéter Commandes** à 2 ou 3. Cela force l'envoi du signal plusieurs fois pour être sûr de réveiller le moteur.

> [!NOTE]
> **Position favorite (MY) :** Si votre moteur ne supporte pas nativement la position "MY", cochez la case **Simuler la position favorite**. L'ESPSomfy-RTS calculera lui-même le temps nécessaire pour atteindre votre position préférée.


---


## 2. Appairage Volet (Pairing)

L'appairage consiste à enregistrer l'adresse de votre ESPSomfy-RTS dans la mémoire du moteur. Cette procédure est identique à l'ajout d'une nouvelle télécommande physique.

> [!IMPORTANT]
> **Le "Jog" est votre seul indicateur :** Les moteurs Somfy ne renvoient aucune confirmation numérique. La seule façon de savoir si l'opération a réussi est d'observer le volet faire un bref mouvement de va-et-vient (le "jog").

**Procédure étape par étape :**

1.  **Ouvir l'assistant** : Cliquer sur le bouton **APPAIRER VOLET** , l'assistant s'affichera et vous indiquera toutes les étapes
2.  **Ouvrez la mémoire du moteur** : Prenez votre télécommande d'origine (déjà fonctionnelle) et appuyez sur le bouton **PROG** au dos jusqu'à ce que le volet fasse un "jog".
3.  **Enregistrement** : Cliquez sur le bouton **PROG** de l'assistant. 
    * Si le volet fait à nouveau un "jog", l'appairage est réussi !
    * S'il ne bouge pas, ne validez pas. Réessayez l'étape 1.
4.  **Valider Enregistrement** : Cliquez sur le bouton **VOLET APPAIRÉ**, l'assistant se fermera de lui-même, le bouton **APPAIRER VOLET** est devenu **DÉAPPAIRER VOLET**

    <img width="873" height="841" alt="Copie d&#39;écran_20260302_212014" src="https://github.com/user-attachments/assets/541cd76b-51da-4335-9af8-f8a0315333aa" />

> [!WARNING]
> **Honnêteté logicielle :** L'application vous demandera de confirmer si le volet a bougé. Ne dites pas "Oui" s'il ne l'a pas fait, sinon vous devrez passer par une procédure de désappairage pour recommencer proprement.

> [!NOTE]
> ** **Désappairer volet** : suivre exactement le même processus que l'appairage
> **Fonctionnement en "Bascule" (Toggle)** : L'appairage et le désappairage utilisent la même commande. Si le volet fait plus d'un va-et-vient, vous venez probablement de supprimer le lien au lieu de le créer.
> **Portée Radio** : Comme le souligne l'auteur, la portée de l'ESPSomfy-RTS est impressionnante ("par-delà les collines et les vallons"). Si l'appairage échoue, le problème est rarement la distance, mais plutôt le mode programmation du moteur qui s'est refermé trop vite.

---

### 3. Liaison de télécommande (Link Remote)

Pour que l'ESPSomfy-RTS puisse suivre précisément la position de vos volets, il doit "écouter" vos télécommandes physiques. Si vous ne liez pas vos télécommandes, l'interface affichera une position erronée dès que vous utiliserez un bouton réel.

> [!IMPORTANT]
> **Cas des Groupes :** Si vous avez une télécommande (ex: Telis 4 canaux) qui commande plusieurs volets en même temps, vous devez lier ce canal à **chaque volet** défini dans l'interface.

**Procédure de liaison :**

1.  **Ouvrez l'assistant** : Dans la fenêtre d'édition du volet, cliquez sur le bouton **LIER TÉLÉCOMMANDE**.
2.  **Mise en écoute** : L'interface passe en mode "écoute" et attend un signal radio.
3.  **Action physique** : Appuyez simplement sur un bouton de votre télécommande réelle (le bouton **MONTER** est le plus simple).
4.  **Détection automatique** : Dès que l'ESPSomfy-RTS entend le signal, il capture l'adresse de la télécommande et ferme l'assistant automatiquement.

<img width="873" src="https://github.com/user-attachments/assets/4faa4a56-267b-497c-abea-b83f2558866b" />


Une fois l'assistant fermé un bloc s'affiche indiquant l'adresse et le code de votre télécommande.

> [!NOTE]
>Pour supprimer l'apparaige de votre télécommande il suffit simplement de cliquer sur la croix rouge dans la liste des télécommandes liées pour la supprimer. 
>Vous pouvez lier autant de télécommandes ou de capteurs que vous le souhaitez à un même volet.

<img width="879" height="180" alt="Copie d&#39;écran_20260303_193240" src="https://github.com/user-attachments/assets/aef87e61-5e90-47ed-a0c1-a86883d37b9c" />

### 4. Liaison des Capteurs (Linking Sensors)

Si vous possédez des capteurs automatiques (comme le capteur de soleil/vent **Soliris** ou le capteur de vent **Eolis**), vous devez également les lier à vos volets ou stores, exactement comme s'il s'agissait d'une télécommande manuelle.

Bien que ces capteurs n'envoient pas de commandes "bouton", l'ESPSomfy-RTS intercepte leurs signaux radio et les traduit en actions (ex: "Le vent souffle trop fort, le store remonte"). Sans cette liaison, votre interface ne saura pas que le store s'est replié par sécurité.

**Procédure pour les capteurs :**

La méthode est identique à celle d'une télécommande (**LIER TÉLÉCOMMANDE**), mais vous devez forcer le capteur à émettre un signal pendant que l'assistant est en écoute.

* **Options pour déclencher le signal :**
    * Faire tourner l'anémomètre (le "moulinet") rapidement (un sèche-cheveux ou un souffleur de feuilles font l'affaire).
    * Couvrir le capteur solaire pour simuler un changement de luminosité.
    * Appuyer brièvement sur le bouton **PROG** du capteur s'il en possède un.
    * *L'astuce de l'auteur :* Agiter un os de poulet cru en l'air jusqu'à ce que la fenêtre disparaisse. Ça n'aide pas techniquement, mais ça fera parler vos voisins et vous donnera une idée pour le dîner.

Une fois que l'ESPSomfy-RTS entend le signal du capteur, l'assistant se ferme et le capteur apparaît dans la liste des appareils liés.

### 5. Définir Code (Rolling Code)

L'ESPSomfy-RTS vous permet de modifier manuellement le "Rolling Code" d'un volet. Cependant, cette fonctionnalité est à utiliser avec une **extrême prudence**.

> [!CAUTION]
> **Risque de désynchronisation :** Chaque commande envoyée incrémente ce code de 1 dans la mémoire du moteur. Si le code envoyé par l'ESPSomfy-RTS ne correspond pas à celui attendu par le moteur (à l'intérieur d'une petite fenêtre de tolérance), le moteur ignorera la commande par sécurité.

> [!NOTE]
> * **Utilité :** Cette option est principalement informative ou utile en cas de restauration d'une configuration sur un nouveau module.
> * **Conséquence d'une erreur :** Si vous désynchronisez le code, vous devrez probablement réinitialiser complètement la mémoire du moteur (procédure souvent fastidieuse).
> * **Conseil :** Vous pouvez cliquer sur le bouton **DÉFINIR CODE** juste pour satisfaire votre curiosité et voir la valeur actuelle, mais ne modifiez rien à moins de savoir exactement ce que vous faites. L'application veille sur vous, mais elle ne peut pas empêcher une erreur de saisie manuelle !

<img width="899" height="704" alt="Copie d&#39;écran_20260303_205757" src="https://github.com/user-attachments/assets/c63aa1ed-da06-4fef-a0a7-8f49200a9720" />


---


# GROUPES

ESPSomfy-RTS permet de créer des groupes de volets. Contrairement à une exécution séquentielle (un volet après l'autre), cette fonctionnalité utilise une **adresse radio unique** partagée pour une synchronisation parfaite.

<img alt="Capture d’écran 2026-03-03 à 21 20 29" src="https://github.com/user-attachments/assets/04b82b16-b7ce-4605-bd07-3ea96f36a40e" />

### Caractéristiques techniques

* **Capacité** : Vous pouvez créer jusqu'à **14 Groupes**.
* **Synchronisation native** : Une seule commande est diffusée. Tous les moteurs reçoivent l'ordre simultanément et démarrent en même temps.
* **Performance radio** : Réduit considérablement le trafic sur la fréquence 433.xxMHz, évitant les collisions de signaux.
* **Limitation technique** : Les groupes ne supportent pas le positionnement en pourcentage (%). En raison des différences de timing entre chaque moteur, les commandes sont limitées à **MONTER**, **DESCENDRE** et **STOP (MY)**.



### Ajouter et Éditer un Groupe

La gestion des groupes est identique à celle des volets individuels :

1.  **Accès** : `Somfy` > `Groupes`.
2.  **Ajout** : Cliquez sur le bouton **Ajouter Groupe**. 
    > * *Note : Vous devez enregistrer le groupe avec un nom avant de pouvoir l'appairer.*
    > * Les boutons `haut`, `my` et `bas` sont grisé et inactifs tant qu'au moins un volet n'a pas été ajouté au groupe.


###  Paramètres du Groupe

* **Nom** : Identifiant du Groupe (ex: *Groupe Salon*). Limité à **20 caractères**. Vous pouvez utiliser n'importe quel caractère imprimable.
* **Pièce** : Permet d'assigner le Groupe à une zone (par défaut : **Accueil**).
* **Protocole** : Généralement **RTS** (56-bit). Vous avez néanmoins le choix d'utiliser `RTW`, `RTV`.
    * **RTS** : Protocole standard.
    * **RTW** : Ce protocole est apparu en Europe sous la marque ASA Motors.
    * **RTV** : Variante du protocole où les moteurs sont marqués pour fonctionner à **433.92 MHz**.
      > _Si vous avez par exemple défini **RTW** lors que la configuration de la Radio alors **RTW** sera proposé par defaut._
* **Bits** : Vous pouvez choisir entre **56-bit** et **80-bit**. Les modèles à molette d'orientation (Tilt) utilisent souvent le **80-bit**.
  > Si vous avez défini **80-bit** lors que la configuration de la Radio alors **80-bit** sera proposé par defaut et vice-versa.
* **ID Télécommande (Adresse)** : Un identifiant unique de 24 bits. 

*  **Visualisation :** Cette partie vous permet d'observer le comportement des volets dans votre groupes directement pendant la configuration. Cela vous évite de multiplier les allers-retours avec la page d'accueil pour tester vos réglages.
   > * Comme dit quelques lignes plus haut, les boutons `haut`, `my` et `bas` sont grisé et inactifs tant qu'au moins un volet n'a pas été ajouté au groupe.
   <img width="878" height="102" alt="Copie d&#39;écran_20260304_183851" src="https://github.com/user-attachments/assets/9da61612-2044-4ce3-8b33-29a70ffcfd38" />
 

* **Commandes (Inverser)** : À utiliser si les volets descendent quand vous appuyez sur "Monter". 
  > *Note :* Monter n'est pas descendre. Si c'est inversé, votre moteur est mal configuré et vous devriez normalement inverser le sens sur le moteur lui-même. Cette case vous permet toutefois d'enverser le comportement dans l'application.
* **Répéter commandes** : Par défaut, l'ordre est envoyé une fois, puis répété une fois. 
  > *Conseil :* Augmentez cette valeur (jusqu'à 4 max) pour les moteurs à batterie qui "s'endorment" et sont lents à se réveiller. Ne l'augmentez pas inutilement : l'ESP ne peut rien entendre quand il parle !

> [!NOTE]
> Une fois que vous avez cliqué sur le bouton **AJOUTER GROUPE** :  
> * le bouton est remplacé par **SAUVEGARDER GROUPE**, ce qui vous permettra de modifier les paramettres de votre groupe si vous faites des changements à l'avenir
> * Le bouton **ASSORCIER VOLET** apparait, nous allons donc pouvoir associer un volet dans le groupe


### Associer Volet au Groupe

Pour qu'un moteur réponde au groupe, il doit enregistrer l'adresse du groupe dans sa mémoire. Répétez ces étapes pour chaque moteur membre :

1.  **Lancer l'assistant** : Cliquez sur **ASSOCIER VOLET**.
    <img width="878" alt="Copie d&#39;écran_20260304_195634" src="https://github.com/user-attachments/assets/c390020c-3460-45ff-b884-92e3eba1b4b0" />

2.  **Sélection** : Choisissez le volet à intégrer au groupe puis cliquez sur **SUIVANT**.
    <img width="878" height="687" alt="Copie d&#39;écran_20260304_195727" src="https://github.com/user-attachments/assets/33db879c-a6ba-49c3-b7b6-2c0d556cf6fa" />
on** : Choisissez le volet à intégrer au groupe puis cliquez sur **SUIVANT**.

3.  **Ouvrir la mémoire** : Prenez la télécommande individuelle du volet et appuyez sur le bouton **PROG** (au dos) jusqu'au va-et-vient (jog) du volet.
4.  **Confirmation** : Un popup vous demande de confirmer si le volet a bien effectué son mouvement.
    <img width="881" height="787" alt="Copie d&#39;écran_20260304_195752" src="https://github.com/user-attachments/assets/c1cd152a-18b4-448d-a52f-a09223826370" />

5.  **Validation** : Cliquez sur **APPAIRER AU GROUPE**. Le volet effectue un second "jog" pour confirmer l'enregistrement.

    <img  alt="Copie d&#39;écran_20260304_195819" src="https://github.com/user-attachments/assets/f3c71b43-9c32-447e-ae4b-5d1b4a4885f5" />

6.  **Finalisation** : Confirmez une dernière fois dans le popup final.

    <img alt="Copie d&#39;écran_20260304_195826" src="https://github.com/user-attachments/assets/f39cdfbd-07ab-44f6-96b2-5f14241803dd" />



Félicitations ! Vous avez un volet dans votre groupe et les boutons de commande sont désormais actifs.

<img width="881" height="397" alt="Copie d&#39;écran_20260304_195835" src="https://github.com/user-attachments/assets/d49af573-dd06-424b-af71-c9d073667bb8" />


> [!TIP]  
> * Puisque l'adresse du groupe est physiquement enregistrée dans la mémoire du moteur, sa suppression nécessite une procédure de "désassociation" radio.
> * Pour retirer un volet du groupe, cliquez sur la **croix rouge** dans la liste des volets associés et suivez le même processus.
> * Cette étape est indispensable pour que le moteur "oublie" l'adresse du groupe et ne réponde plus aux commandes collectives.

---


# Répéteur (Repeaters)

L'ESPSomfy-RTS inclut une fonction de répétition de signal. L'appareil "écoute" les trames radio de vos télécommandes physiques et les réémet instantan

<img alt="Capture d’écran 2026-03-04 à 21 16 56" src="https://github.com/user-attachments/assets/e8f992dd-3ed7-49c0-b7f2-14dd142b8a12" />
ément pour étendre leur portée.


### Pourquoi utiliser le Répéteur ?
Cette fonction est utile lorsqu'une télécommande physique est située trop loin d'un volet pour l'actionner directement. L'ESPSomfy-RTS capte le signal et le renvoie avec la puissance de sa propre radio, servant ainsi de "pont" entre la télécommande et le moteur.

### ⚙️ Fonctionnement technique
* **Analyse de trame** : À chaque réception, l'ESPSomfy-RTS vérifie si l'adresse source figure dans sa liste de répéteurs.
* **Moment de silence** : Pour éviter les collisions radio (deux émetteurs parlant en même temps), le système attend un bref instant de silence radio après la fin de l'émission originale avant de répéter la trame.
* **Portée** : La portée de l'ESPSomfy-RTS étant généralement supérieure à celle d'une petite télécommande, le signal répété atteint plus facilement les moteurs cibles.


### ⚠️ Précautions et Limitations
L'utilisation de répéteurs augmente le trafic radio. Un usage excessif peut saturer la bande de fréquence 433 MHz.

> [!CAUTION]
> **Risque de boucle infinie (Infinite Loop) :**
> Si vous possédez plusieurs appareils ESPSomfy-RTS, **ne configurez jamais la même télécommande comme répéteur sur plus d'un appareil**. 
> Les appareils se renverraient le signal mutuellement à l'infini (A répète vers B, B répète vers A, etc.), paralysant totalement votre installation radio. **Une télécommande = Un seul appareil répéteur.**


###  Configurer un Répéteur

La procédure est automatisée grâce à la fonction de scan :

1.  **Accès** : Allez dans la section `Somfy` > Onglet `Repeaters`.
2.  **Lancer le scan** : Cliquez sur le bouton **CHERCHER TÉLÉCOMMANDE** (*Scan Remote*).
3.  **Capture** : L'assistant s'affiche. Appuyez sur n'importe quel bouton de votre télécommande physique.

    <img alt="Copie d&#39;écran_20260304_211703" src="https://github.com/user-attachments/assets/069700fd-e024-4b96-b043-9e353e19e055" />

4.  **Confirmation** : Dès que le signal est entendu, l'assistant se ferme et l'adresse de la télécommande est ajoutée à la liste des répéteurs actifs.

    <img alt="Copie d&#39;écran_20260304_211624" src="https://github.com/user-attachments/assets/67547532-da60-476f-998c-8dac11aa8dd1" />

---

# Télécommande Virtuelle (Virtual Remote)

La **Télécommande Virtuelle** vous permet d'utiliser l'interface comme une véritable télécommande physique, autorisant des combinaisons de touches et des pressions de différentes durées.

<img  alt="Capture d’écran 2026-03-04 à 23 54 20" src="https://github.com/user-attachments/assets/6fb1ed5b-09a8-4607-b3b5-52cf9b26a07b" />


### Pourquoi utiliser la Télécommande Virtuelle ?
Cet outil est indispensable si vous n'avez aucune télécommande physique sous la main. Il permet de :
* **Appairer un moteur neuf** ou réinitialisé (Factory Reset).
* **Régler les fins de course** du moteur grâce aux combinaisons de touches.
* **Ajouter d'autres télécommandes** physiques à votre installation.
* **Simuler des capteurs** comme les dispositifs Sunis ou Eolis.


### Utilisation de l'interface

1.  **Sélection** : Utilisez le menu déroulant en haut de l'onglet pour choisir le volet que vous souhaitez piloter.
2.  **Pressions longues** : Pour effectuer un appui long (ex: bouton PROG), effectuez un clic long (ou un appui long sur écran tactile) sur le bouton concerné.
3.  **Combinaisons** : Vous pouvez cliquer sur plusieurs boutons simultanément pour envoyer des commandes complexes (ex: Haut + Bas ou bien Bas + My).
4.  **Commandes étendues (80-bit)** : Les commandes spécifiques comme *Step*, *Favorite* ou *Stop* ne s'afficheront que si votre moteur est défini en mode **80 bits** dans ses réglages.

> [!IMPORTANT]
> Assurez-vous d'avoir sélectionné le bon volet avant toute manipulation !


### Scénario : Configuration sans télécommande physique
Si vous partez de zéro avec un moteur vierge :
1. Réinitialisez votre moteur (procédure constructeur).
2. Créez un volet dans l'onglet **Shades** de l'ESPSomfy-RTS.
3. Allez dans **Virtual Remote**, sélectionnez ce volet.
4. Utilisez les boutons virtuels pour réaliser la procédure d'appairage et le réglage des limites comme vous le feriez avec une télécommande Telis ou Situo.


