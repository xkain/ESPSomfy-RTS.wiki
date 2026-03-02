### 📋 Liste des types de moteurs et fonctionnalités

Le choix du type détermine l'icône affichée ainsi que les contrôles disponibles sur l'interface.

| Icône | Nom | Description | Fonctions |
| :---: | :--- | :--- | :--- |
| ![Roller Shade](https://github.com/user-attachments/assets/c7ec65be-8fe9-4889-9a5b-a7d58d32529b) | **Store enrouleur** | Toile pleine qui s'élève ou s'abaisse via un tube rotatif supérieur. | Haut, Bas, My |
| ![Shutter](https://github.com/user-attachments/assets/b253781e-1335-45ad-ae43-dc73e4a29ec4) | **Volet roulant** | Tablier composé de lames articulées s'enroulant dans un coffre. | Haut, Bas, My, Soleil |
| ![Blind](https://github.com/user-attachments/assets/117d8283-510d-40b4-b9b3-50d49ea603d2) | **Store Vénitien** | Lames reliées par des cordons. Inclut souvent un mécanisme d'inclinaison (Tilt). | Haut, Bas, My, Tilt, Soleil |
| ![Drapery Left](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/d72cc04b-ba8b-4fe6-9fc1-d7e1b756d3a9) | **Rideau (Gauche)** | Tringle coulissante qui s'ouvre de la droite vers la gauche (fixé à gauche). | Haut, Bas, My, Soleil |
| ![Drapery Right](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/3452a716-c4f8-413e-a1bc-7c37ae254a2d) | **Rideau (Droite)** | Tringle coulissante qui s'ouvre de la gauche vers la droite (fixé à droite). | Haut, Bas, My, Soleil |
| ![Drapery Center](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/6bafd84b-fb8c-494a-8e3b-387ceafb775c) | **Rideau (Central)** | Rideau à deux panneaux s'ouvrant depuis le centre vers les côtés. | Haut, Bas, My, Soleil |
| ![Awning](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/742aea43-6d6b-4a46-b2f3-6e159ab867a6) | **Store banne** | Mécanisme horizontal qui se déploie pour couvrir une zone (terrasse). | Haut, Bas, My, Soleil |
| ![Garage 1](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/3205c98c-ec31-418a-b8e2-a48c2e23b54a) | **Garage (1 b.)** | Moteur avec une seule fonction cyclique (Toggle). **Note :** privilégiez la version 3 boutons si possible. | Cycle, Lumière |
| ![Garage 3](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/461d710b-a19e-4316-8cee-dea116bcf894) | **Garage (3 b.)** | Porte de garage utilisant des commandes distinctes : Ouvrir, Fermer et Stop. | Haut, Bas, My, Lumière |
| ![Dry Contact](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/a673d89e-fd1b-44e6-820c-41fd13923148) | **Contact Sec** | Appareils RTS pilotant des relais simples (ON/OFF alterné). | Cycle |
| ![Dry Contact 2](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/a673d89e-fd1b-44e6-820c-41fd13923148) | **Contact Sec (2 b.)** | Micro-récepteurs utilisant un bouton pour l'ouverture et l'autre pour la fermeture. | Haut, Bas |
| ![Gate Left](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/47bf8d7e-6451-4872-9406-f900e7af5ed1) | **Portail (Gauche)** | Contrôleur où Haut ouvre et Bas ferme. Vantail représenté à gauche. | Haut, Bas, My |
| ![Gate Right](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/8f941b68-969b-4851-b58c-a6bd295e12a9) | **Portail (Droite)** | Contrôleur où Haut ouvre et Bas ferme. Vantail représenté à droite. | Haut, Bas, My |
| ![Gate Center](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/eb7c7a7b-929e-4e6d-93f9-7d57daff8f5c) | **Portail (Double)** | Portail à deux battants s'ouvrant depuis le centre vers les côtés. | Haut, Bas, My |

---

> [!TIP]
> **Conseil pour les portes de garage :** Même si votre télécommande physique n'a qu'un bouton, essayez le type **Garage (3-button)**. La plupart des moteurs récents gèrent nativement les ordres séparés, ce qui est beaucoup plus fiable pour l'automatisation.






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

* **Capacité** : Vous pouvez créer jusqu'à **16 pièces**.
* **Gestion de l'accueil** : Tous les volets non assignés à une pièce spécifique sont regroupés par défaut dans la pièce principale nommée **Accueil**.
* **Flexibilité** : Chaque nom de pièce dispose de son propre quota de **20 caractères**.


### Comment configurer vos pièces ?

1. Rendez-vous dans l'onglet **Somfy** > **Pièces**.

<p align="center">
  <img width="800" alt="Onglet Pièces" src="https://github.com/user-attachments/assets/ed6a837e-cd55-4bfc-972a-8fad8967783b" />
</p>

2. Cliquez sur le bouton **AJOUTER PIÈCE**, entrez le nom souhaité, puis validez en cliquant à nouveau sur **AJOUTER PIÈCE**.

<p align="center">
  <img width="800" alt="Ajout de pièce" src="https://github.com/user-attachments/assets/da46bf06-8d25-4cde-88c1-a50ad4088e1b" />
</p>

> [!NOTE]
> Une fois la pièce créée, le bouton se transforme en **SAUVEGARDER PIÈCE**. Cela vous permet de modifier le nom à tout moment. Une fois l'édition terminée, votre nouvelle pièce apparaît dans la liste.

3. Une fois créées, ces pièces seront disponibles dans les menus déroulants lors de la configuration de vos **Volets** ou de vos **Groupes**.

> [!TIP]
> **Astuce d'organisation :** Vous pouvez réorganiser l'ordre d'affichage de vos pièces très facilement grâce à un système de **Glisser/Déposer** directement dans la liste.


---
---
---
---

# VOLETS (Shades)


Commencez par cliquer sur le Bouton ***AJOUTER VOLET** cela vous permettra d'accéder à la page de création d'une "identité numérique" pour votre appareil. Pour que le système fonctionne parfaitement et reste synchronisé avec vos télécommandes physiques, il a besoin de connaître les caractéristiques techniques de votre moteur (Nom, Type, temps de course, type de protocole, etc.).

<img alt="Capture d’écran 2026-03-02 à 17 24 54" src="https://github.com/user-attachments/assets/b7da6631-d9d1-4075-865f-e40767ec568e" />


### ⚙️ Caractéristiques Techniques
* **Capacité** : ESPSomfy-RTS peut gérer jusqu'à **32 moteurs**.
* **Adresse Radio** : Un identifiant unique (24-bit). L'appareil en génère un par défaut (basé sur l'adresse MAC). **Ne le changez pas après l'appairage.**
* **Temps de course (Timing)** : Le temps en millisecondes (1s = 1000ms) pour faire un trajet complet.
* **Télécommande liée (Linke Remote)** : Télécommande physique déjà existante que l'ESPSomfy-RTS doit surveiller pour rester synchronisé.
* **Capteurs** : Si votre appareil dispose de capteur solaire par exemple, vous pourrez l'activer ici.


## ⚙️ Configuration d'un Volet (Détails)

Chaque volet possède des paramètres spécifiques qui permettent d'ajuster sa précision et son comportement radio. Voici la description détaillée de chaque champ:


### Identification et Type
* **Nom** : Identifiant du volet (ex: *Salon*). Limité à **20 caractères**. Vous pouvez utiliser n'importe quel caractère imprimable.
* **Pièce** : Permet d'assigner le volet à une zone (par défaut : **Accueil**).
* **Type** : Définit l'icône et les boutons de contrôle. Le type identifie aussi les fonctions disponibles (ex: seuls les stores ont une gestion d'inclinaison/Tilt).


* **Protocole** : Généralement **RTS** (56-bit). Vous avez néanmoins le choix d'utiliser `RTW`, `RTV`, `IO-Relay` ou `IO_Remote`.
    * **RTS** : Protocole standard.
    * **RTW** : Ce protocole est apparu en Europe sous la marque ASA Motors.
    * **RTV** : Variante du protocole où les moteurs sont marqués pour fonctionner à **433.92 MHz**.
    * _Pour **IO-Relay** et **IO_Remote** : Veuillez vous référer à la page [Contrôle des moteurs avec GPIO](url)._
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
  * *L'avis de l'auteur :* "Honnêtement, monter n'est pas descendre. Si c'est inversé, votre moteur est mal configuré et vous devriez normalement inverser le sens sur le moteur lui-même. Cette case vous permet toutefois de vivre dans ce 'monde à l'envers' tout en ayant les bons boutons dans l'application."
* **Position (Inverser %)** : Par défaut, **100% = Fermé** (logique Somfy). Cochez cette case si vous tenez absolument à ce que 100% signifie "Ouvert".

#### Fiabilité et Fonctions Spéciales
* **Répéter commandes** : Par défaut, l'ordre est envoyé une fois, puis répété une fois. 
  * *Conseil :* Augmentez cette valeur (jusqu'à 4 max) pour les moteurs à batterie qui "s'endorment" et sont lents à se réveiller. Ne l'augmentez pas inutilement : l'ESP ne peut rien entendre quand il parle !
* **Favoris (Simuler)** : Si votre moteur ne supporte pas nativement l'enregistrement d'une position "MY", l'application simulera cet arrêt en calculant le temps de trajet nécessaire depuis n'importe quel point.

---

### Prochaines Étapes
Une fois les réglages validés et le volet ajouté via le bouton **AJOUTER VOLET**, de nouvelles options apparaissent :

1. **Sauvegarder Volet** : Enregistre vos modifications.
2. **Appairer le Volet** : Lance la procédure pour lier numériquement l'ESP au moteur (le moteur doit être en mode "Prog").
3. **Lier Télécommande** : Permet à l'ESPSomfy-RTS d'écouter vos télécommandes physiques existantes. Vous pouvez lier jusqu'à **5 canaux** par volet. Au-delà, l'auteur suggère avec humour de "simplifier votre vie car vous avez des télécommandes partout".

---
---
---

| Paramètre | Conseil de configuration |
| :--- | :--- |
| **Nom** | Soyez précis (ex: "Baie Vitrée"). Limité à 20 caractères. |
| **Type** | Choisissez l'icône qui correspond (Volet, Store, Portail, Garage). |
| **Temps Haut/Bas** | **Important :** Chronométrez votre volet. Si la descente prend 12,5s, entrez `12500`. |
| **Inverser Pos.** | Par défaut, 100% = Fermé. Cochez cette case si vous préférez 100% = Ouvert. |

#### 2. Appairage (Pairing)
Une fois le volet créé, il faut "marier" l'ESPSomfy-RTS au moteur :
1. Prenez votre télécommande d'origine.
2. Appuyez sur le bouton **PROG** au dos jusqu'à ce que le volet fasse un bref va-et-vient (jog).
3. Sur l'interface ESPSomfy-RTS, dans la fenêtre du volet, cliquez sur **APPAIRER LE VOLET**, puis sur le bouton **PROG** qui s'affiche à l'écran.
4. Le volet doit refaire un va-et-vient : c'est réussi !

#### 3. Liaison de télécommande (Link Remote)
Pour que l'application sache quand vous utilisez vos vraies télécommandes :
1. Cliquez sur **LIER TÉLÉCOMMANDE**. L'interface se met en écoute.
2. Appuyez simplement sur le bouton **MONTER** de votre télécommande physique.
3. L'application détecte l'adresse et ferme la fenêtre automatiquement.

---

### 💡 Conseils

> [!IMPORTANT]
> **Le secret de la précision :** Prenez une minute pour chronométrer réellement vos volets. Le poids du tablier fait que la montée est souvent plus lente que la descente. Si vous réglez ces temps précisément, votre interface sera toujours parfaitement synchronisée avec la réalité.

> [!TIP]
> **Moteurs "paresseux" (Batteries) :** Si un volet ne répond pas de temps en temps (notamment ceux sur batterie qui "s'endorment"), augmentez le réglage **Répéter Commandes** à 2 ou 3. Cela force l'envoi du signal plusieurs fois pour être sûr de réveiller le moteur.

> [!NOTE]
> **Position favorite (MY) :** Si votre moteur ne supporte pas nativement la position "MY", cochez la case **Simuler la position favorite**. L'ESPSomfy-RTS calculera lui-même le temps nécessaire pour atteindre votre position préférée.




# GROUPES
# RÉPÉTEUR
# TÉLÉCOMMANDE VIRTUELLE