# 📝 Write-up — Investigation / Journal de bord (Opération AEGIS)

|  |  |
| --- | --- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/2) |
| **Catégorie** | Forensics (log de vol ArduPilot) |
| **Difficulté** | Moyen |
| **Date** | déc. 2026 |
| **Flag** | `RM{2026-11-09T06:41:06Z:GPS1}` |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/2

## 1. Énoncé

Dans le journal de bord embarqué (écrit par l'autopilote, indépendant du sol), identifier la source de position que l'appareil s'est mis à suivre en plein vol :
- l'instant UTC de sa **première** trame,
- son numéro d'instance tel qu'il figure dans le champ `I` des messages GPS (**pas** le numéro affiché dans les messages texte — c'est le piège).

Format du flag : `RM{<timestamp UTC>:GPS<I>}`

## 2. Recon & analyse

Le log DataFlash de l'autopilote enregistre capteurs, décisions et changements d'état, bien plus finement que la liaison. Deux déclics :

**1) Format du fichier** — le `.bin` n'est pas une archive. `file` dit « data », `binwalk` ne trouve rien. Mais `xxd` montre un marqueur `a3 95` en tête de chaque record + de l'ASCII « FMT », « VER », « Type,Length,Name,Format,Columns ». Signature `a3 95` + `FMT` = **log ArduPilot DataFlash**. On ne code pas de parseur : `pymavlink` sait le lire.

**2) Le piège de numérotation** — l'appareil a deux GPS. Les messages texte parlent de « GPS 2 », mais le champ `I` des messages GPS est indexé **à partir de 0** : le « GPS 2 » humain = instance `I:1`… et le flag veut la valeur du champ `I`. La source suivie = GPS d'instance `I=1`, qui s'écrit `GPS1` dans le flag.

## 3. Résolution

1. Récupérer le log, le décompresser.
2. Identifier le format :
   ```bash
   file log_*.bin        # → "data" (non reconnu)
   xxd log_*.bin | head  # → marqueur a3 95 + ASCII FMT / VER / colonnes
   binwalk log_*.bin     # → rien (pas une archive : fausse piste)
   ```
3. Reconnaître la signature `a3 95` + `FMT` = ArduPilot DataFlash. Parser :
   ```bash
   mavlogdump.py --format json log_*.bin
   ```
4. Comparer les GPS au même instant via le champ `I` : `I:0` (GPS1) = trajectoire normale, `I:1` (GPS2 humain) = position décalée.
5. Prendre la **première** trame GPS avec `I:1`, recaler l'horloge en UTC. `TimeUS` = microsecondes depuis le démarrage (pas une heure absolue) ; l'heure absolue vient des champs `GWk` (semaine GPS) + `GMS` (ms dans la semaine), convertis en UTC (époque GPS 1980-01-06, moins ~18 s intercalaires).
6. Flag = heure UTC de cette première trame + `GPS<valeur de I>`.

## 4. Exploit & preuves

Ce que confirment les messages du log (temps depuis le démarrage) :

- `03:06.8` — **GPS 2 SPECIFIED AS MAVLINK** : le second « GPS » arrive par le canal MAVLink (vecteur d'injection de la mission 1).
- `03:42` — MODE AUTO : mission normale.
- `09:48.8` — **EKF3 IMU0 IS USING GPS 2** : l'estimateur bascule sur la source spoofée.
- `10:09.5` — MODE GUIDED : changement de mode provoqué (cf. `MAV_CMD_DO_SET_MODE` de la mission 1).
- `10:22.6` — GPS 2 LOST 3D FIX, puis `10:23.1` — EKF3 IMU0 IS USING GPS 1 : la source pirate décroche, retour au vrai GPS.

*(Captures de trajectoire — plan de vol jaune / décrochage rouge — à remettre dans `./assets/`.)*

## 5. Leçon à retenir

- Un `.bin` qui sort en « data » n'est pas forcément chiffré/compressé : cherche d'abord un marqueur récurrent + de l'ASCII lisible. Un format maison trahit souvent son schéma en clair (ici le dictionnaire `FMT`).
- Toujours utiliser l'outil officiel du format quand il existe (`pymavlink`) plutôt que réinventer un parseur.
- Attention aux numérotations : l'humain compte à partir de 1, les logs à partir de 0. Lire la question à la lettre évite de rendre le mauvais numéro.
