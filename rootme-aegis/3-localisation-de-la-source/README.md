# 📝 Write-up — Localisation de la source (Opération AEGIS)

|  |  |
| --- | --- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/3) |
| **Catégorie** | RF (radiofréquence) / géolocalisation |
| **Difficulté** | — |
| **Date** | déc. 2026 |
| **Flag** | `RM{PYL-AC04}` |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/3

## 1. Énoncé

Retrouver d'où partait l'ordre envoyé au drone. Pour émettre, il fallait être à portée de l'emprise : 4 antennes de surveillance spectrale ont toutes capté l'émission. À partir de ces 4 captations, localiser l'émetteur.

## 2. Recon & analyse

**Multilatération.** Chaque antenne qui entend le signal donne une portée = un cercle de positions possibles autour d'elle. On croise les cercles : l'émetteur est à l'intersection commune. 3 cercles suffisent en théorie (2D) ; le 4e lève l'ambiguïté et absorbe le bruit.

## 3. Résolution

1. Ouvrir la console des 4 antennes, relever la portée de chacune.
2. Tracer les 4 cercles sur la zone (centre = antenne, rayon = portée).
3. Repérer le point d'intersection commun aux 4 cercles.
4. Identifier l'installation située à ce point.

## 4. Exploit & preuves

Point d'intersection → installation `PYL-AC04`.

## 5. Leçon à retenir

La multilatération, c'est la trilatération GPS prise à l'envers : au lieu qu'un récepteur se localise à partir de plusieurs émetteurs connus, c'est l'infrastructure (plusieurs capteurs fixes) qui localise un émetteur inconnu en croisant les portées. En RF réelle on utilise plutôt la différence de temps d'arrivée (TDoA) entre capteurs synchronisés ; ici le CTF simplifie avec des portées directes. Un même signal entendu par ≥3 capteurs fixes = émetteur localisable.
