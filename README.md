# Surveillance Station Recording — Script pyscript pour Home Assistant

Contrôlez le démarrage et l'arrêt de l'enregistrement continu de vos caméras **Synology Surveillance Station** directement depuis Home Assistant, via l'API Synology.

---

## Prérequis : pyscript

[pyscript](https://github.com/custom-components/pyscript) est une intégration custom pour Home Assistant qui permet d'exécuter des scripts Python complets, avec accès aux services HA et à des bibliothèques Python tierces comme `requests`.

### Installation via HACS

1. Dans HACS → **Intégrations** → `+` → cherchez **pyscript**
2. Installez, puis redémarrez Home Assistant
3. Ajoutez dans `configuration.yaml` :

```yaml
pyscript:
  allow_all_imports: true
```

4. Redémarrez à nouveau Home Assistant.

---

## Installation du script dans **pyscript**

### 1. Configuration

Avant de déposer le script, ouvrez `surveillance_station_recording.py` et mettez à jour les paramètres suivants :

```python
# Paramètres de configuration
serveur_surveillance_station = "http://votre-synology-ip:5000"  # Remplacez par votre serveur
log_surveillance_station = "votre-utilisateur"  # Remplacez par votre log
mdp_surveillance_station = "[MOT_DE_PASSE]"  # Mot de passe pour l'API
```

### 2. Emplacement du fichier

Déposez le fichier dans le dossier pyscript de votre configuration Home Assistant :

```
config/pyscript/surveillance_station_recording.py
```

### 3. Prise en compte du script par **pyscript**

Deux options :

**Option A — Redémarrer Home Assistant**

**Option B — Recharger uniquement pyscript** (recommandé) en créant ce script dans vos automatisations HA :

```yaml
alias: Reload pyscript
description: |-
  **Statut :** Finalisé
  **Evolution :** Aucune
  **Rôle :** Recharge l'intégration pyscript sans redémarrer HA.
  **Fonctionnement :**
  1. Appelle `pyscript.reload` pour recharger tous les scripts Python.
sequence:
  - action: pyscript.reload
    metadata: {}
    data: {}
mode: restart
```

---

## Utilisation

Le service exposé est `pyscript.surveillance_station_recording`. Il prend deux paramètres :

| Paramètre | Type | Valeurs | Description |
|---|---|---|---|
| `actionRecord` | string | `start` / `stop` | Action à effectuer |
| `camerasNum` | list | ex: `[1, 3, 6]` | Liste des IDs de caméras |

> Les IDs correspondent aux identifiants internes Synology, visibles dans Surveillance Station → Caméra → Propriétés.

### Exemples

#### Démarrer l'enregistrement (caméras 3, 6 et 7)

```yaml
action: pyscript.surveillance_station_recording
data:
  actionRecord: start
  camerasNum:
    - 3
    - 6
    - 7
```

#### Arrêter l'enregistrement (caméras 1, 2 et 4)

```yaml
action: pyscript.surveillance_station_recording
data:
  actionRecord: stop
  camerasNum:
    - 1
    - 2
    - 4
```

---

## Fichiers

- [`surveillance_station_recording.py`](surveillance_station_recording.py) — le script pyscript à déposer dans `config/pyscript/`

---

## 📄 Licence

Cette configuration est partagée sous licence MIT. Libre à vous de l'adapter à votre installation.
