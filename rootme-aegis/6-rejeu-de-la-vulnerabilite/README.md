# 📝 Write-up — Rejeu de la vulnérabilité (Opération AEGIS)

|                      |                                                                  |
| -------------------- | ---------------------------------------------------------------- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/6)                        |
| **Catégorie**        | Pentest / MAVLink                                                |
| **Difficulté**       | Difficile                                                        |
| **Date**             | déc. 2026                                                        |
| **Flag**             | `RM{...}` _(à compléter — renvoyé en message texte sur le lien)_ |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/6

## 1. Énoncé

Prouver que l'attaque subie par le drone est reproductible, pour que le rapport d'incident débouche sur le chiffrement de la liaison de toute la flotte. Un appareil identique tourne en vol simulé sur un banc isolé, sa liaison de commande exposée en TCP. Rejouer l'attaque du 9 novembre de bout en bout → l'appareil renvoie le flag par message texte.

## 2. Recon & analyse

Même constat que les missions précédentes : le lien MAVLink n'est ni authentifié ni chiffré. Un tiers peut se connecter et rejouer l'attaque complète :

- injecter une source GPS leurrée (spoofing, position décalée de ~1,4 km),
- puis forcer un changement de mode (`MAV_CMD_DO_SET_MODE`, `custom_mode 15`).

Le code de l'attaquant est récupéré tel quel (dans un `lost+found`). Le vrai déclic : tout le script n'est pas « l'attaque » — il contient de la plomberie liée à l'opération réelle du 9 novembre, à distinguer de l'exploit pour le rejouer sur le banc.

Le `cfg.json` recoupe les flags précédents :

| Paramètre                    | Valeur            | Correspond à                                        |
| ---------------------------- | ----------------- | --------------------------------------------------- |
| `source_system`              | 42                | le sysid inconnu de _Capture du lien_ (l'attaquant) |
| `offset_north/east`          | 1180 / -760 m     | le décalage ~1,4 km du GPS leurre (_Investigation_) |
| `start_utc` + `mode_delay_s` | 06:41:05 + 22,4 s | = 06:41:27, l'heure du `DO_SET_MODE` (mission 1)    |
| `custom_mode`                | 15                | le mode forcé                                       |

## 3. Résolution

**1. Recon — se connecter au banc en TCP**

```bash
python3 -m venv ~/mavlink-venv
source ~/mavlink-venv/bin/activate
pip install pymavlink mavproxy
mavproxy.py --master=tcp:sandbox.armee-air-espace.challenges.root-me.pro:5760
# → Detected vehicle 7:1, armé, mode AUTO, 1055 m. Lien ouvert, sans auth. sysid véhicule = 7 (≠ cfg)
```

**2. Lire l'outil de l'attaquant — classer chaque bloc de `main()`**

- **Plomberie** (liée au 9 nov, à neutraliser) :
    - `wait_for_order()` : rendez-vous C2 qui attend un « GO ». Sur un banc isolé il ne viendra jamais → court-circuiter l'appel.
    - `wait_until(start_utc)` : déclencheur horaire calé sur une date passée → rend la main immédiatement, inoffensif.
- **Attaque** (le cœur, à ne pas toucher) : écoute de `GLOBAL_POSITION_INT`, injection `gps_input_send` décalée, puis `DO_SET_MODE` après le délai.

**3. Adapter l'outil au banc (modifs chirurgicales)**

- Connexion série → TCP. Préfixe `tcp:` obligatoire (sinon pymavlink part en UDP → `OSError: [Errno 99]`). En TCP, pas de baud.
    ```json
    "serial_port": "tcp:sandbox.armee-air-espace.challenges.root-me.pro:5760"
    ```
- `target_system` : de 1 (drone du 9 nov) → 7 (véhicule du banc, vu dans mavproxy). Sinon le `DO_SET_MODE` part dans le vide.
- Neutraliser l'appel `wait_for_order(cfg)` (commenter l'appel, pas juste la fonction).
- Imports manquants : `import time`, `from datetime import datetime, timezone`.

**4. Écouter la réponse** — le flag revient en `STATUSTEXT`, ajouter une boucle d'écoute (TCP bidirectionnel) après l'injection :

```python
print("Injection terminée, j'écoute la réponse...")
deadline = time.time() + 20
while time.time() < deadline:
    msg = link.recv_match(type="STATUSTEXT", blocking=True, timeout=5)
    if msg is not None:
        print("TEXTE:", msg.text)
```

**5. Lancer**

- Fermer mavproxy d'abord (il tient le socket TCP — un seul client à la fois).
- Venv activé, se placer dans le dossier du `cfg.json` (le script fait `open("./cfg.json")`), puis `python3 replay.py`.
- Le flag apparaît parmi les `STATUSTEXT`, sous la forme `RM{...}`.

## 4. Exploit & preuves

Chaîne rejouée : connexion TCP au banc → neutralisation de la plomberie C2 → injection GPS leurrée → `MAV_CMD_DO_SET_MODE` (custom_mode 15) → lecture du `STATUSTEXT` renvoyé = flag.

_(Script `replay.py` adapté + `cfg.json` à joindre dans `./assets/`.)_

## 5. Leçon à retenir

- **Sécu** : le lien MAVLink en clair ne permet pas seulement d'écouter et de spoofer des capteurs — il permet de piloter l'appareil depuis l'extérieur. Rejouer l'attaque = la preuve d'exploitabilité qui justifie le chiffrement + l'authentification du lien sur toute la flotte. C'est la conclusion des missions AEGIS réunies.
- **Méthode / pentest** : du code d'attaquant « live » embarque de la plomberie opérationnelle (C2, fenêtre horaire, support série) qu'il faut isoler de l'exploit pour le rejouer dans un autre contexte (banc TCP).
- **MAVLink pratique** : une connexion TCP est bidirectionnelle (lecture + écriture sur le même objet) ; le transport se choisit par le préfixe (`tcp:`) ; le type `STATUSTEXT` = les messages texte.
