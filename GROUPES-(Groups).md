Un groupe commande plusieurs équipements **en une seule émission radio**, sur une adresse qui lui
est propre. Ce n'est pas une boucle qui envoie l'ordre à chacun l'un après l'autre : les moteurs
reçoivent la même trame au même instant et démarrent ensemble.

---

<img width="100%" src="https://github.com/user-attachments/assets/b00222df-bf72-4b75-9520-d9d95111085d" />

## 1. Ce qu'un groupe fait, et ce qu'il ne fait pas

Un groupe possède sa propre **adresse de télécommande**, exactement comme une télécommande
physique. Chaque moteur membre enregistre cette adresse dans sa mémoire ; ensuite, une seule trame
les atteint tous.

| | |
| --- | --- |
| **Nombre de groupes** | 14 au maximum |
| **Équipements par groupe** | 30, soit la totalité de vos équipements |
| **Commandes disponibles** | **Monter**, **My**, **Descendre** |
| **Position en pourcentage** | non |

> [!NOTE]
> **Pourquoi pas de pourcentage ?** Atteindre une position intermédiaire suppose de chronométrer
> la course du moteur, puis de l'arrêter. Les moteurs d'un groupe n'ont ni la même course ni la
> même vitesse : un arrêt commun les laisserait à des hauteurs différentes. Le groupe s'en tient
> donc aux trois ordres qui ne dépendent d'aucun minutage.

Après l'émission, l'appareil met à jour la position de **chaque membre** dans son suivi interne,
sans émettre quoi que ce soit de plus. C'est ce qui fait bouger les cartes des équipements
concernés sur le [[Tableau de bord]] alors qu'une seule trame est partie.

> [!TIP]
> L'économie radio n'est pas un détail. Dix équipements commandés individuellement, c'est dix
> trames et leurs répétitions sur la même fréquence, avec le risque que certaines se télescopent.
> Un groupe, c'est une trame.

## 2. Créer un groupe

1. **Accès** : `Somfy` > `Groupes`.
2. **Ajout** : cliquez sur `AJOUTER GROUPE`, donnez-lui un nom, puis enregistrez.

> [!IMPORTANT]
> **Tant que le groupe n'est pas créé, deux choses ne s'affichent pas du tout** — ni grisées, ni
> inactives : **absentes de la page**.
>
> * la zone de visualisation et ses trois boutons **Monter**, **My** et **Descendre** ;
> * le bouton `ASSOCIER UN ÉQUIPEMENT`.
> <img width="880" src="https://github.com/user-attachments/assets/213a06d2-3e78-41ca-bc72-e2d46ae6783a" />
>
> Elles apparaissent au premier enregistrement. Avant lui, le groupe n'a ni adresse ni membre :
> il n'y a rien à commander et rien à quoi s'associer.

Une fois le groupe enregistré :

* le bouton `AJOUTER GROUPE` devient `SAUVEGARDER GROUPE`, pour vos modifications ultérieures ;
* le bouton `ASSOCIER UN ÉQUIPEMENT` apparaît.

## 3. Les paramètres

| Paramètre | Ce qu'il fait |
| --- | --- |
| **Nom** | Jusqu'à 20 caractères, n'importe quel caractère imprimable. |
| **Pièce** | Range le groupe dans une pièce — **Accueil** par défaut. C'est ce qui alimente le filtre du [[Tableau de bord]] — voir [[Pièces (Rooms)]]. |
| **Protocole** | **RTS** (standard), **RTW** (marque ASA Motors en Europe) ou **RTV** (variante calée sur 433,92 MHz). |
| **Bits** | **56-bit** ou **80-bit**. Les moteurs à molette d'orientation utilisent souvent le 80-bit. |
| **ID Télécommande** | L'adresse 24 bits propre au groupe, celle que les moteurs retiendront. |
| **Commandes (Inverser)** | Si le groupe descend quand vous demandez de monter. |
| **Répéter commandes** | De **aucune répétition** à **7 fois**. Une répétition par défaut. |

> [!NOTE]
> **Protocole** et **Bits** reprennent par défaut ce que vous avez choisi dans
> [[Configurer la Radio]]. Si vous y avez réglé RTW et 80-bit, un nouveau groupe arrive en RTW
> 80-bit.

> [!TIP]
> **Inverser les commandes est un pansement.** Si un moteur descend quand on lui dit de monter,
> c'est son propre sens qui est à corriger, sur le moteur. La case existe pour les cas où ce n'est
> pas possible.

> [!IMPORTANT]
> **N'augmentez la répétition que si vous en avez besoin** — typiquement un moteur à batterie, lent
> à se réveiller. Pendant qu'il émet, l'appareil n'écoute pas : chaque répétition inutile est du
> temps d'écoute perdu.

### La zone de visualisation

<img width="445" src="https://github.com/user-attachments/assets/c0b0bec2-83a6-4dc4-99a0-622bed944ce2" />

Trois boutons pour essayer le groupe sans quitter la page de configuration, ce qui évite les
allers-retours avec le tableau de bord.

Ils restent **grisés** tant qu'aucun équipement n'est associé : sans membre, la trame ne ferait
rien bouger.

## 4. Associer un équipement

L'adresse du groupe doit entrer dans la mémoire de chaque moteur. C'est une opération radio, à
refaire pour chaque membre.

1. **Lancez l'assistant** avec `ASSOCIER UN ÉQUIPEMENT`.

   <img width="729" src="https://github.com/user-attachments/assets/b52a65d8-9ef4-4793-8ef5-e7e0ed2c3085" />

2. **Choisissez l'équipement**, puis `SUIVANT`.

   <img width="729" src="https://github.com/user-attachments/assets/f32bc497-cef9-48fa-a9b6-2c9495a3961f" />

3. **Ouvrez la mémoire du moteur** : sur la télécommande individuelle de cet équipement, maintenez
   le bouton `PROG` au dos jusqu'au va-et-vient du moteur.

   <img width="729" src="https://github.com/user-attachments/assets/c0811c73-da71-4067-8a8e-9fbe062e3bcc" />

4. **Confirmez** que le mouvement a bien eu lieu.

   <img width="729" src="https://github.com/user-attachments/assets/76237059-b23c-46ad-aaf8-4deb701cb0e0" />

5. **Validez** avec `APPAIRER AU GROUPE`. Le moteur effectue un second va-et-vient : il vient
   d'enregistrer l'adresse.

   <img alt="Copie d&#39;écran_20260304_195819" src="https://github.com/user-attachments/assets/f3c71b43-9c32-447e-ae4b-5d1b4a4885f5" />

6. **Confirmez** une dernière fois.

   <img width="768" src="https://github.com/user-attachments/assets/39bfa784-d590-401d-bd87-fafd137fc612" />

L'équipement apparaît dans la liste des membres, et les boutons de visualisation s'activent.

<img width="800" src="https://github.com/user-attachments/assets/14ffd268-539d-4a5a-b0db-802ec035adb8" />

## 5. Retirer un équipement

La **croix rouge** en face d'un membre, dans la liste des équipements associés. L'assistant
redéroule la même procédure radio, en sens inverse.

> [!IMPORTANT]
> **Ce retrait n'est pas qu'un réglage.** L'adresse du groupe est écrite dans la mémoire du moteur,
> pas dans l'appareil : sans cette procédure, le moteur continuerait de répondre aux commandes du
> groupe même après avoir disparu de la liste. Ne supprimez donc pas un groupe avant d'en avoir
> retiré ses membres — sinon il faudra recréer un groupe à la même adresse pour les détacher.

---

## Étape suivante

* [[EQUIPEMENTS]] — créer un équipement et l'appairer à son moteur.
* [[Tableau de bord]] — la carte de groupe, et le filtre par pièce.
* [[Pièces (Rooms)]] — ranger groupes et équipements.

