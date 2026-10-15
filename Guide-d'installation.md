Cette page couvre la **première installation** d'ESPSomfy-RTS : écrire la puce entière par USB,
depuis un navigateur, sans rien installer sur votre ordinateur. C'est la voie à prendre dans deux
cas — une puce qui n'a jamais reçu ce firmware, et un appareil qui tourne aujourd'hui sous le
firmware d'origine de **rstrouse**.

Une fois l'appareil en service, vous n'y revenez plus : les versions suivantes s'installent depuis
l'interface, en deux clics — voir [[Mettre à jour]].

---

## 1. Pourquoi par USB, et pas depuis l'interface

L'appareil tient en deux partitions, le firmware et l'interface web, et une **table de partition**
qui dit où chacune commence. Les mises à jour par l'interface réécrivent les partitions, jamais la
table : elles supposent une puce déjà découpée à la bonne mesure.

L'image dite **onboard** est la seule à contenir l'ensemble — chargeur d'amorçage, table de
partition, firmware et interface. Elle écrase la puce du premier au dernier octet, et c'est
précisément ce qu'il faut pour une première installation.

| Votre situation | La voie à prendre |
| --- | --- |
| Puce neuve, ou firmware d'un autre projet | **Cette page** — USB, image `onboard` |
| Firmware d'origine de rstrouse | **Cette page** — USB, image `onboard` |
| Déjà sous ce firmware | [[Mettre à jour]], depuis l'interface |

> [!WARNING]
> **Ne passez pas du firmware de rstrouse à celui-ci par sa page Firmware.** Cette route n'est pas
> prise en charge : elle ne remplace qu'une moitié du système, et laisse une interface et un
> firmware qui ne se comprennent pas. L'installation complète par USB est la seule voie.

## 2. Prérequis

* Un ordinateur avec **Google Chrome** ou **Microsoft Edge**. Safari et Firefox ne prennent pas
  correctement en charge Web Serial, la technologie qui permet au navigateur de parler au port USB.
* Un **câble USB de données**. Beaucoup de câbles fournis avec des chargeurs ne transportent que
  l'alimentation : avec ceux-là, aucun port n'apparaîtra.
* L'image `onboard` correspondant à votre puce, décompressée.

## 3. Télécharger la bonne image

Rendez-vous sur la page des *releases* du projet et ouvrez la section **Assets** de la dernière
version. Elle publie treize fichiers ; pour une installation par USB, **un seul vous concerne** :
celui dont le nom contient `onboard`.

<img height="400" alt="Section Assets d'une release" src="https://github.com/user-attachments/assets/51431f92-0c4d-4ea1-ae82-21cc32131880" />

| Votre puce | Le fichier à prendre |
| --- | --- |
| ESP32 classique, sans PSRAM | `SomfyController.onboard.esp32.bin.zip` |
| ESP32 avec PSRAM (WROVER) | `SomfyController.onboard.esp32wrover.bin.zip` |
| ESP32-S2 | `SomfyController.onboard.esp32s2.bin.zip` |
| ESP32-S3, flash de 4 Mo | `SomfyController.onboard.esp32s3_4mb.bin.zip` |
| ESP32-S3, flash de 8 Mo | `SomfyController.onboard.esp32s3_8mb.bin.zip` |
| ESP32-C3 | `SomfyController.onboard.esp32c3.bin.zip` |

**Décompressez l'archive** pour obtenir le `.bin` qu'elle contient : c'est ce fichier que vous
donnerez au navigateur, pas le `.zip`.

> [!NOTE]
> Les deux **éditions préassemblées** reposent toutes les deux sur une puce ESP32 sans PSRAM :
> prenez `SomfyController.onboard.esp32.bin.zip`, pour le modèle Wi-Fi comme pour le modèle
> Ethernet. Voir [[Boîtiers préassemblés]].

> [!TIP]
> Les douze autres fichiers ne servent qu'aux mises à jour d'un appareil déjà installé, et leur
> rôle est détaillé dans
> [Les fichiers d'une release](Mettre-à-jour#2-les-fichiers-dune-release).

## 4. Avant d'écraser : la sauvegarde

Si un appareil est déjà en service — sous ce firmware ou sous celui de rstrouse — **prenez une
sauvegarde avant de flasher**. L'image `onboard` efface la puce entière, configuration comprise :
équipements, groupes, pièces, réseau, tout disparaît.

Depuis l'interface actuelle, onglet `Système` > sous-onglet `Firmware`, le bouton
`Sauvegarde de la configuration` télécharge un fichier `.backup` dans votre navigateur. Mettez-le
de côté : vous le rechargerez après l'installation.

## 5. Flasher par USB

1. **Branchez l'appareil** à votre ordinateur avec le câble USB.
2. Ouvrez [**https://web.esphome.io/**](https://web.esphome.io/) dans Chrome ou Edge.
3. Cliquez sur `CONNECT`.

   <img height="600" alt="Bouton Connect de web.esphome.io" src="https://github.com/user-attachments/assets/82252f39-04e8-474b-85f2-5020fd782360" />

4. Une fenêtre liste les ports série. Choisissez le vôtre — souvent nommé `USB Single Serial`,
   `CP210x` ou `CH340` — puis `Connexion`.

   * *Si aucun port n'apparaît : changez de câble, ou installez le pilote CH340 / CP210x
     correspondant à votre carte.*

   <img height="600" alt="Choix du port série" src="https://github.com/user-attachments/assets/64f2faff-87f9-4175-8b38-31f2216a23ff" />

5. Cliquez sur `INSTALL`.

   <img height="600" alt="Bouton Install" src="https://github.com/user-attachments/assets/dac816e9-e66e-450d-bf0f-dfbaa2b11c81" />

6. Cliquez sur `Choisir un fichier` et désignez le `.bin` décompressé à l'étape 3.

   <img height="600" alt="Choix du fichier binaire" src="https://github.com/user-attachments/assets/db221584-f69a-4712-ae15-26dea7cf4794" />

7. Cliquez de nouveau sur `INSTALL` pour lancer l'écriture.
8. **Patientez jusqu'à 100 %.** Ne fermez pas l'onglet et ne débranchez pas le câble.

   <img height="600" alt="Barre de progression du flashage" src="https://github.com/user-attachments/assets/d968653c-1f7b-4186-8d2a-9e900f7d1250" />

9. Un message de succès s'affiche. `LOGS & CONSOLE` vous laisse regarder l'appareil démarrer.

> [!NOTE]
> **Certaines cartes demandent un geste pour accepter l'écriture.** Le D1 Mini se flashe tel quel,
> au simple branchement ; le WT32-ETH01 a besoin qu'on le mette en mode flash — sur l'édition
> Ethernet préassemblée, un bouton-poussoir en face inférieure s'en charge. Voir
> [[Boîtiers préassemblés]] et [[Composants]].

## 6. Premier démarrage

L'appareil sort d'usine sans réseau : il ouvre donc son **propre point d'accès Wi-Fi**.

1. Depuis un téléphone ou un ordinateur, connectez-vous au réseau `ESPSomfyRTS`, sans mot de passe.
2. Ouvrez `http://192.168.4.1`.
3. Si l'interface paraît incomplète, forcez le rafraîchissement du navigateur : **Ctrl + F5** sous
   Windows et Linux, **Cmd + Maj + R** sur Mac.
4. Renseignez votre réseau — la procédure complète, Wi-Fi comme Ethernet, est dans [[Connexion]].

> [!IMPORTANT]
> **Une installation complète efface aussi la préconfiguration des boîtiers préassemblés** :
> fuseau horaire, langue, assignation des GPIO et activation de la radio reviennent aux réglages
> universels. L'interface embarque un assistant qui remet les quatre d'un coup — voir
> [[Boîtiers préassemblés]]. Sans lui, la radio reste muette : rien ne sera émis.

## 7. Si vous veniez du firmware de rstrouse

Rechargez votre `.backup` depuis l'onglet `Système` > sous-onglet `Firmware`. Vos **équipements,
groupes et adresses de télécommande** sont repris : vos moteurs n'ont pas à être réappairés.

* **Un avertissement de compatibilité s'affiche pendant la restauration.** Il est attendu, et ne
  signale pas un échec.
* **L'assignation des GPIO n'est pas restaurée.** Le sélecteur de carte introduit par ce fork ne
  peut pas la deviner depuis un fichier plus ancien : il faut la refaire à la main dans l'onglet
  `Radio` — voir [[Configurer la Radio]].

> [!IMPORTANT]
> Si votre sauvegarde refuse de se charger, [ouvrez une
> issue](https://github.com/xkain/ESPSomfy-RTS/issues). Le fichier peut être analysé et corrigé à
> la main pour redevenir lisible.

---

## Étape suivante

* [[Connexion]] — rejoindre votre réseau, en Wi-Fi ou en Ethernet.
* [[Tableau de bord]] — la visite de l'interface, écran par écran.
* [[Mettre à jour]] — les versions suivantes, depuis l'interface.
