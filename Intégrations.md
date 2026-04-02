# Documentation MQTT ESPSomfy-RTS

## 1. Informations Système (Lecture seule)
Ces sujets fournissent l'état global de l'appareil ESPSomfy-RTS.

| Sujet MQTT (Topic) | Description |
| :--- | :--- |
| `[root topic]/status` | **État de connexion** (LWT). `online` ou `offline`. |
| `[root topic]/mac` | **Adresse MAC** réseau de l'appareil. |
| `[root topic]/ipAddress` | **Adresse IP** actuelle de l'appareil. |
| `[root topic]/host` | **Nom d'hôte** (Hostname) défini. |
| `[root topic]/firmware` | **Version du firmware** installée. |
| `[root topic]/serverId` | **ID Unique** (Chip ID de l'ESP32). |

---

## 2. État des Volets (Shades - Lecture seule)
Informations individuelles publiées automatiquement lors d'un changement d'état.

### Identification et Config
| Sujet MQTT (Topic) | Description |
| :--- | :--- |
| `[root topic]/shades/[shadeId]/shadeId` | ID numérique du volet (1-30). |
| `[root topic]/shades/[shadeId]/name` | Nom personnalisé du volet. |
| `[root topic]/shades/[shadeId]/remoteAddress` | Adresse radio (RTS) du volet. |
| `[root topic]/shades/[shadeId]/proto` | Protocole utilisé : `0`: RTS, `1`: RTW, `2`: RTV. |
| `[root topic]/shades/[shadeId]/inGroup` | `true` si le volet appartient à un groupe. |

### Mouvement et Position
| Sujet MQTT (Topic) | Description |
| :--- | :--- |
| `[root topic]/shades/[shadeId]/direction` | **Mouvement** : `-1` (Monte), `0` (Arrêt), `1` (Descend). |
| `[root topic]/shades/[shadeId]/position` | Position actuelle (0-100%). |
| `[root topic]/shades/[shadeId]/target` | Position cible de levage recherchée. |
| `[root topic]/shades/[shadeId]/tiltPosition` | Position d'inclinaison actuelle (0-100%). |
| `[root topic]/shades/[shadeId]/tiltTarget` | Position d'inclinaison cible recherchée. |
| `[root topic]/shades/[shadeId]/mypos` | Position favorite enregistrée (-1 si non défini). |
| `[root topic]/shades/[shadeId]/myTiltPos` | Inclinaison favorite enregistrée (-1 si non défini). |
| `[root topic]/shades/[shadeId]/lastRollingCode` | Dernier code tournant utilisé. |

### Capteurs et Environnement
| Sujet MQTT (Topic) | Description |
| :--- | :--- |
| `[root topic]/shades/[shadeId]/sunSensor` | Présence d'un capteur associé (`true`/`false`). |
| `[root topic]/shades/[shadeId]/sunFlag` | Mode soleil activé sur le moteur (`0`/`1`). |
| `[root topic]/shades/[shadeId]/sunny` | État d'ensoleillement détecté (`0`/`1`). |
| `[root topic]/shades/[shadeId]/windy` | État du vent détecté (`0`/`1`). |
| `[root topic]/shades/[shadeId]/flags` | Valeur brute (bits) des capteurs et modes. |

---

## 3. État des Groupes (Groups - Lecture seule)
Informations agrégées pour les commandes groupées.

| Sujet MQTT (Topic) | Description |
| :--- | :--- |
| `[root topic]/groups/[groupId]/groupId` | ID numérique du groupe (1-14) |
| `[root topic]/groups/[groupId]/name` | Nom du groupe. |
| `[root topic]/groups/[groupId]/direction` | Mouvement collectif : `-1` (Monte), `0` (Arrêt), `1` (Descend) |
| `[root topic]/groups/[groupId]/sunny` | État soleil pour le groupe (`0`/`1`) |
| `[root topic]/groups/[groupId]/windy` | État vent pour le groupe (`0`/`1`) |

---

## 4. Commandes (Subscribed Topics - Écriture)
Envoyez des messages vers ces sujets pour piloter l'installation. 
*Note : QoS 0 et Retain OFF recommandés.*

### Contrôle des Volets
| Sujet MQTT (Topic) | Action |
| :--- | :--- |
| `[root topic]/shades/[shadeId]/direction/set` | Monte, Stop, Descend (`-1`/`0`/`1`) |
| `[root topic]/shades/[shadeId]/target/set` | Déplace à la position X % (`0`/`100`) |
| `[root topic]/shades/[shadeId]/tiltTarget/set` | Incline à la position X % (`0`/`100`) |
| `[root topic]/shades/[shadeId]/mypos/set` | Définit (ou efface) la position favorite (`0`/`100`) |
| `[root topic]/shades/[shadeId]/position/set` | **Synchro** position (sans mouvement) (`0`/`100`) |

### Contrôle des Groupes
| Sujet MQTT (Topic) | Action |
| :--- | :--- |
| `[root topic]/groups/[groupId]/direction/set` | Commande tout le groupe (`-1`/`0`/`1`) |
| `[root topic]/groups/[groupId]/sunny/set` | Simule soleil pour le groupe (`0`/`1`) |
| `[root topic]/groups/[groupId]/windy/set` | Simule vent pour le groupe (`0`/`1`) |

### Simulation Capteurs (Individuel)
| Sujet MQTT (Topic) | Action |
| :--- | :--- |
| `[root topic]/shades/[shadeId]/sunFlag/set` | Active/Désactive la fonction soleil (`0`/`1`) |
| `[root topic]/shades/[shadeId]/sunny/set` | Simule le capteur soleil (`0`/`1`) |
| `[root topic]/shades/[shadeId]/windy/set` | Simule le capteur vent (`0`/`1`) |

# Auto-Découverte MQTT (Auto Discovery)
ESPSomfy RTS prend en charge l'auto-découverte MQTT. Cependant, si vous utilisez **Home Assistant**, il est fortement recommandé d'utiliser l'intégration dédiée [ESPSomfy-RTS-HA](https://github.com/rstrouse/ESPSomfy-RTS-HA). Le plugin offre bien plus de fonctionnalités, notamment une meilleure gestion des capteurs. Pour les autres plateformes supportant l'auto-découverte MQTT, cette option permet une mise en route très rapide.

### Configuration
1. Accédez à la section **Réseau** de l'interface de configuration.
2. Cochez l'option **Publier découverte**.
3. Renseignez le **sujet racine de découverte** (root discovery topic) dans le champ prévu à cet effet.

<img height="610" alt="Copie d&#39;écran_20260402_092536" src="https://github.com/user-attachments/assets/8b2ea14c-e305-43e5-84ad-e7574e810883" />

---
# Home Assistant : Le Graal de l'Automatisation

L'intégration de **ESPSomfy-RTS** dans **Home Assistant** n'est pas seulement une option, c'est l'aboutissement logique de votre installation. Si ESPSomfy-RTS est le "cerveau" qui parle à vos moteurs, Home Assistant est le "chef d'orchestre" qui donne vie à votre maison.

## Pourquoi est-ce une combinaison gagnante ?

L'utilisation de l'intégration dédiée (via **HACS**) transforme radicalement votre expérience utilisateur :

* **Gestion Native des "Covers" :** Vos volets sont reconnus comme des entités standards (objets "Cover"). Cela vous permet de les piloter à la voix via **Alexa, Google Assistant ou Siri**, de les intégrer à des interfaces tactiles élégantes ou de les commander depuis l'application mobile, que vous soyez dans votre salon ou à l'autre bout du monde.
* **Automatisations Avancées :** Ne vous contentez plus d'un simple bouton. Créez une maison qui anticipe vos besoins :
    * *Arrivée à la maison :* Le portail et le garage s'ouvrent automatiquement dès que votre smartphone est détecté à 100 mètres de la maison.
    * *Simulation de Présence :* Durant vos vacances, Home Assistant anime vos volets de façon aléatoire pour simuler une activité réelle et dissuader toute intrusion.
    * *Rythme Circadien :* Programmez un réveil doux avec une ouverture progressive 10 minutes avant votre lever, et une fermeture automatique précise au coucher du soleil.
* **Synchronisation Parfaite :** Contrairement à une télécommande classique qui envoie un signal "dans le vide", cette intégration remonte l'état des volets en temps réel. De plus, chaque groupe créé dans ESPSomfy-RTS est instantanément importé dans Home Assistant avec toutes ses commandes associées.
* **Indépendance Totale du Cloud :** Tout le système fonctionne en réseau local (Local Control). Pas de dépendance aux serveurs Somfy, pas de coupure en cas de panne internet et une latence quasi nulle. Vos volets répondent au doigt et à l'œil, instantanément.

Une fois vos automatisations configurées pour répondre à vos scénarios de vie, vous n'aurez plus jamais besoin de chercher une télécommande. C'est un véritable **"game changer"** pour le confort de votre foyer, la technologie s'efface pour laisser place à un quotidien parfaitement fluide.



## 🛠️ Installation via HACS

Si vous êtes un utilisateur de Home Assistant, oubliez les configurations manuelles fastidieuses. Rendez-vous sur le dépôt officiel pour une installation simplifiée en quelques clics :

| Ressource | Lien de téléchargement |
| :--- | :--- |
| **Dépôt Intégration** | [ESPSomfy-RTS pour Home Assistant](https://github.com/rstrouse/ESPSomfy-RTS-HA) |



[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration) 

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=rstrouse&repository=espsomfy-rts-ha)

> [!TIP]
> L'utilisation de l'intégration native plutôt que du MQTT pur dans Home Assistant permet une synchronisation bidirectionnelle plus fluide et une configuration automatique de toutes vos entités (volets, groupes et capteurs).
