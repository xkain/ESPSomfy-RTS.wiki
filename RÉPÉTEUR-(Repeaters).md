> [!IMPORTANT]
> **Cette page a déménagé.** Ce wiki n'est plus mis à jour et fermera à terme. Version à jour : **[Répéteurs →](https://xkain.github.io/ESPSomfy-RTS/guide/v2/somfy/repeaters/)**
>
> **This page has moved.** This wiki is no longer updated and will eventually close. Up-to-date version: **[English documentation →](https://xkain.github.io/ESPSomfy-RTS/guide/en/v2/somfy/repeaters/)**

L'ESPSomfy-RTS inclut une fonction de répétition de signal. L'appareil "écoute" les trames radio de vos télécommandes physiques et les réémet instantan

<img width="100%" src="https://github.com/user-attachments/assets/aaf9ad38-1a64-4b46-a261-017064c22063" />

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
2.  **Lancer le scan** : Cliquez sur le bouton `CHERCHER TÉLÉCOMMANDE` (*Scan Remote*).
3.  **Capture** : L'assistant s'affiche. Appuyez sur n'importe quel bouton de votre télécommande physique.

    <img width="500" src="https://github.com/user-attachments/assets/fdef6143-d291-44ab-aee6-5b74795da43d" />

4.  **Confirmation** : Dès que le signal est entendu, l'assistant se ferme et l'adresse de la télécommande est ajoutée à la liste des répéteurs actifs.

    <img width="500" src="https://github.com/user-attachments/assets/1fce0791-a3d0-490a-aeaa-8adce6a38129" />
