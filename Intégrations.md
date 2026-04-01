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
| `[root topic]/shades/[shadeId]/shadeId` | ID numérique du volet (1-32). |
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
| `[root topic]/groups/[groupId]/groupId` | ID numérique du groupe (1-16). |
| `[root topic]/groups/[groupId]/name` | Nom du groupe. |
| `[root topic]/groups/[groupId]/direction` | Mouvement collectif : `-1` (Monte), `0` (Arrêt), `1` (Descend). |
| `[root topic]/groups/[groupId]/sunny` | État soleil pour le groupe (`0`/`1`). |
| `[root topic]/groups/[groupId]/windy` | État vent pour le groupe (`0`/`1`). |

---

## 4. Commandes (Subscribed Topics - Écriture)
Envoyez des messages vers ces sujets pour piloter l'installation. 
*Note : QoS 0 et Retain OFF recommandés.*

### Contrôle des Volets
| Sujet MQTT (Topic) | Payload | Action |
| :--- | :--- | :--- |
| `[root topic]/shades/[shadeId]/direction/set` | `-1`, `0`, `1` | Monte, Stop, Descend. |
| `[root topic]/shades/[shadeId]/target/set` | `0-100` | Déplace à la position X %. |
| `[root topic]/shades/[shadeId]/tiltTarget/set` | `0-100` | Incline à la position X %. |
| `[root topic]/shades/[shadeId]/mypos/set` | `0-100` | Définit (ou efface) la position favorite. |
| `[root topic]/shades/[shadeId]/position/set` | `0-100` | **Synchro** position (sans mouvement). |

### Contrôle des Groupes
| Sujet MQTT (Topic) | Payload | Action |
| :--- | :--- | :--- |
| `[root topic]/groups/[groupId]/direction/set` | `-1`, `0`, `1` | Commande tout le groupe. |
| `[root topic]/groups/[groupId]/sunny/set` | `0`, `1` | Simule soleil pour le groupe. |
| `[root topic]/groups/[groupId]/windy/set` | `0`, `1` | Simule vent pour le groupe. |

### Simulation Capteurs (Individuel)
| Sujet MQTT (Topic) | Payload | Action |
| :--- | :--- | :--- |
| `[root topic]/shades/[shadeId]/sunFlag/set` | `0`, `1` | Active/Désactive la fonction soleil. |
| `[root topic]/shades/[shadeId]/sunny/set` | `0`, `1` | Simule le capteur soleil. |
| `[root topic]/shades/[shadeId]/windy/set` | `0`, `1` | Simule le capteur vent. |

# Auto-Découverte MQTT (Auto Discovery)
ESPSomfy RTS prend en charge l'auto-découverte MQTT. Cependant, si vous utilisez **Home Assistant**, il est fortement recommandé d'utiliser l'intégration dédiée (plugin). Le plugin offre bien plus de fonctionnalités, notamment une meilleure gestion des capteurs. Pour les autres plateformes supportant l'auto-découverte MQTT, cette option permet une mise en route très rapide.

### Configuration
1. Accédez à la section **Network** de l'interface de configuration.
2. Cochez l'option **Publish Discovery**.
3. Renseignez le **sujet racine de découverte** (root discovery topic) dans le champ prévu à cet effet.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/d7493eb9-db0a-4504-a4b6-db9f4a794030)

---

# 🏠 Home Assistant
Nous y voilà : la raison principale de tout ce projet ! Intégrer vos volets roulants dans Home Assistant. Si vous êtes un utilisateur de Home Assistant, rendez-vous sur le dépôt officiel pour l'installer via **HACS**.

| Ressource | Lien |
| :--- | :--- |
| **Dépôt de l'intégration** | [Interface Home Assistant ESPSomfy-RTS](https://github.com/rstrouse/ESPSomfy-RTS-HA) |

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration) 

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=rstrouse&repository=espsomfy-rts-ha)

> [!TIP]
> L'utilisation de l'intégration native plutôt que du MQTT pur dans Home Assistant permet une synchronisation bidirectionnelle plus fluide et une configuration automatique de toutes vos entités (volets, groupes et capteurs).
