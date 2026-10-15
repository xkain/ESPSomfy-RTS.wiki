ESPSomfy-RTS permet de créer des groupes d'équipements. Contrairement à une exécution séquentielle (un équipement après l'autre), cette fonctionnalité utilise une **adresse radio unique** partagée pour une synchronisation parfaite.

<img width="100%" src="https://github.com/user-attachments/assets/b00222df-bf72-4b75-9520-d9d95111085d" />

### Caractéristiques techniques

* **Capacité** : Vous pouvez créer jusqu'à **14 Groupes**.
* **Synchronisation native** : Une seule commande est diffusée. Tous les moteurs reçoivent l'ordre simultanément et démarrent en même temps.
* **Performance radio** : Réduit considérablement le trafic sur la fréquence 433.xxMHz, évitant les collisions de signaux.
* **Limitation technique** : Les groupes ne supportent pas le positionnement en pourcentage (%). En raison des différences de timing entre chaque moteur, les commandes sont limitées à **MONTER**, **DESCENDRE** et **STOP (MY)**.



### Ajouter et Éditer un Groupe

La gestion des groupes est identique à celle des équipements individuels :

1.  **Accès** : `Somfy` > `Groupes`.
2.  **Ajout** : Cliquez sur le bouton **Ajouter Groupe**. 
    > * *Note : Vous devez enregistrer le groupe avec un nom avant de pouvoir l'appairer.*
    > * Tant que le groupe n'est pas enregistré, les boutons `haut`, `my`, `bas` et le bouton **ASSOCIER UN ÉQUIPEMENT** ne sont **pas affichés** : il n'y a encore rien à commander.


###  Paramètres du Groupe

* **Nom** : Identifiant du Groupe (ex: *Groupe Salon*). Limité à **20 caractères**. Vous pouvez utiliser n'importe quel caractère imprimable.
* **Pièce** : Permet d'assigner le Groupe à une zone (par défaut : **Accueil**).
* **Protocole** : Généralement **RTS** (56-bit). Vous avez néanmoins le choix d'utiliser `RTW`, `RTV`.
    * **RTS** : Protocole standard.
    * **RTW** : Ce protocole est apparu en Europe sous la marque ASA Motors.
    * **RTV** : Variante du protocole où les moteurs sont marqués pour fonctionner à **433.92 MHz**.
      > _Si vous avez par exemple défini **RTW** lors de la configuration de la Radio alors **RTW** sera proposé par defaut._
* **Bits** : Vous pouvez choisir entre **56-bit** et **80-bit**. Les modèles à molette d'orientation (Tilt) utilisent souvent le **80-bit**.
  > Si vous avez défini **80-bit** lors de la configuration de la Radio alors **80-bit** sera proposé par defaut et vice-versa.
* **ID Télécommande (Adresse)** : Un identifiant unique de 24 bits. 

*  **Visualisation :** Cette partie vous permet d'observer le comportement des équipements de votre groupe directement pendant la configuration. Cela vous évite de multiplier les allers-retours avec la page d'accueil pour tester vos réglages.
   > * Elle n'apparaît qu'une fois le groupe enregistré, et les boutons `haut`, `my` et `bas` restent alors **grisés** tant qu'aucun équipement n'y a été associé.
   <img width="878" height="102" alt="Copie d&#39;écran_20260304_183851" src="https://github.com/user-attachments/assets/9da61612-2044-4ce3-8b33-29a70ffcfd38" />
 

* **Commandes (Inverser)** : À utiliser si les équipements descendent quand vous appuyez sur "Monter". 
  > *Note :* Monter n'est pas descendre. Si c'est inversé, votre moteur est mal configuré et vous devriez normalement inverser le sens sur le moteur lui-même. Cette case vous permet toutefois d'inverser le comportement dans l'application.
* **Répéter commandes** : Par défaut, l'ordre est envoyé une fois, puis répété une fois. 
  > *Conseil :* Augmentez cette valeur (jusqu'à **7** répétitions) pour les moteurs à batterie qui "s'endorment" et sont lents à se réveiller. Ne l'augmentez pas inutilement : l'ESP ne peut rien entendre quand il parle !

> [!NOTE]
> Une fois que vous avez cliqué sur le bouton **AJOUTER GROUPE** :  
> * le bouton est remplacé par **SAUVEGARDER GROUPE**, ce qui vous permettra de modifier les paramètres de votre groupe si vous faites des changements à l'avenir
> * Le bouton **ASSOCIER UN ÉQUIPEMENT** apparait, nous allons donc pouvoir associer un équipement dans le groupe


### Associer équipement au Groupe

Pour qu'un moteur réponde au groupe, il doit enregistrer l'adresse du groupe dans sa mémoire. Répétez ces étapes pour chaque moteur membre :

1.  **Lancer l'assistant** : Cliquez sur **ASSOCIER UN ÉQUIPEMENT**.

    <img width="729" src="https://github.com/user-attachments/assets/1fe41172-f621-4269-a066-286c45e12a14" />

2.  **Sélection** : Choisissez l'équipement à intégrer au groupe puis cliquez sur **SUIVANT**.
    
    <img width="729" src="https://github.com/user-attachments/assets/f32bc497-cef9-48fa-a9b6-2c9495a3961f" />

3.  **Ouvrir la mémoire** : Prenez la télécommande individuelle de l'équipement et appuyez sur le bouton **PROG** (au dos) jusqu'au va-et-vient (jog) de l'équipement.

    <img width="729" src="https://github.com/user-attachments/assets/c0811c73-da71-4067-8a8e-9fbe062e3bcc" />

4.  **Confirmation** : Un popup vous demande de confirmer si l'équipement a bien effectué son mouvement.

    <img width="729" src="https://github.com/user-attachments/assets/76237059-b23c-46ad-aaf8-4deb701cb0e0" />

5.  **Validation** : Cliquez sur **APPAIRER AU GROUPE**. L'équipement effectue un second "jog" pour confirmer l'enregistrement.

    <img  alt="Copie d&#39;écran_20260304_195819" src="https://github.com/user-attachments/assets/f3c71b43-9c32-447e-ae4b-5d1b4a4885f5" />

6.  **Finalisation** : Confirmez une dernière fois dans le popup final.

    <img width="768" src="https://github.com/user-attachments/assets/39bfa784-d590-401d-bd87-fafd137fc612" />

Félicitations ! Vous avez un équipement dans votre groupe et les boutons de commande sont désormais actifs.

<img width="881" height="397" alt="Copie d&#39;écran_20260304_195835" src="https://github.com/user-attachments/assets/d49af573-dd06-424b-af71-c9d073667bb8" />


> [!TIP]  
> * Puisque l'adresse du groupe est physiquement enregistrée dans la mémoire du moteur, sa suppression nécessite une procédure de "désassociation" radio.
> * Pour retirer un équipement du groupe, cliquez sur la **croix rouge** dans la liste des équipements associés et suivez le même processus.
> * Cette étape est indispensable pour que le moteur "oublie" l'adresse du groupe et ne réponde plus aux commandes collectives.