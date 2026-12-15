# 📝 Write-up — Capture du lien (Opération AEGIS)

|  |  |
| --- | --- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/1) |
| **Catégorie** | Réseau / MAVLink |
| **Difficulté** | Facile |
| **Date** | déc. 2026 |
| **Flag** | `RM{2026-11-09T06:41:27Z:MAV_CMD_DO_SET_MODE}` |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/1

## 1. Énoncé

À partir de la capture de **tout** le trafic radio reçu par le drone, retrouver l'ordre que la station sol n'a **pas** émis (injecté par un tiers). Donner l'instant exact de réception en UTC + le nom MAVLink de la commande.

Format du flag : `RM{<timestamp UTC>:<MAV_CMD_...>}`

## 2. Recon & analyse

Symptômes : la position du drone saute, il abandonne son plan de vol — mais le journal de la station sol est **vide** sur la période. Donc l'ordre ne vient pas du sol → un tiers a injecté une commande MAVLink.

Le déclic : en MAVLink, chaque équipement s'identifie par un **System ID (sysid)** en clair dans l'en-tête de chaque trame. Il n'y a que deux acteurs légitimes ; un sysid inconnu = l'attaquant.

| IP | sysid | Qui |
| --- | --- | --- |
| 192.0.2.21 | 1 | le drone |
| 192.0.2.10 | 255 | la station sol |
| — | 42 | émetteur inconnu (**attaquant**) |

## 3. Résolution

1. **Recon** — se repérer dans les timestamps pour cadrer la fenêtre de l'incident (saut de position + abandon du plan de vol).
2. **Protocole** — décodage manuel de l'en-tête MAVLink pour comprendre sa structure (STX, longueur, séquence, sysid = 6e octet en v2, compid, msgid).
3. **Outil** — installer le dissecteur MAVLink pour Wireshark (décodage auto, plus besoin de lire les octets à la main).
4. **Filtrer par sysid** → isoler le 42.
5. Lire la trame du sysid 42 : elle porte la commande + son heure UTC de réception.
6. Construire le flag = heure UTC + nom MAVLink de la commande.

## 4. Exploit & preuves

- Filtre Wireshark sur le sysid attaquant (42).
- Trame isolée : `MAV_CMD_DO_SET_MODE` reçue à `2026-11-09T06:41:27Z`.

## 5. Leçon à retenir

Le sysid MAVLink est un simple champ en clair, non authentifié : n'importe qui à portée radio peut forger une trame avec un sysid arbitraire et piloter l'appareil. Détecter l'intrusion = surveiller les sysid « hors liste », comme repérer une MAC/IP non autorisée sur un réseau.

> Note : sysid = 6e octet en MAVLink v2 (STX 0xFD). En v1 (STX 0xFE), c'est le 4e octet.
