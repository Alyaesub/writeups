# 📝 Write-up — Attribution Forensic (Opération AEGIS)

|  |  |
| --- | --- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/5) |
| **Catégorie** | Forensics / attribution (recoupement de registre) |
| **Difficulté** | Facile |
| **Date** | déc. 2026 |
| **Flag** | `RM{2026-10-26:Bruno_Tessier}` |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/5

## 1. Énoncé

Le boîtier n'a pas franchi la clôture tout seul. Tout matériel qui entre sur l'emprise est enregistré à l'arrivée (étiquette du matériel + nom de la personne qui l'apporte). Le registre de l'année est fourni.

Objectif : retrouver le boîtier dans le registre d'entrée et relever la **date** d'entrée + le **nom** de celui qui l'a apporté.

## 2. Recon & analyse

Attribution par recoupement : on ne cherche pas au hasard, on croise avec ce qu'on sait déjà du boîtier depuis les missions précédentes (type de matériel retrouvé sur place, indices d'étiquette, pylône concerné). L'entrée qui colle à tous ces critères donne la date + le porteur.

## 3. Résolution

1. Ouvrir le registre d'entrée du matériel (année concernée).
2. Recouper avec les indices des missions précédentes : le matériel retrouvé au pied du pylône (type de boîtier / étiquette) et ce qu'on sait de la source.
3. Filtrer les entrées correspondant à ce matériel, isoler la bonne.
4. Relever la date d'entrée et le nom de la personne qui l'a apporté.

## 4. Exploit & preuves

Entrée du registre correspondant au boîtier → `2026-10-26`, apporté par `Bruno Tessier`.

## 5. Leçon à retenir

L'attribution finale passe souvent par le monde physique/administratif, pas par la technique : un registre d'entrée, un badge, une étiquette. Le maillon faible d'une intrusion est fréquemment la trace papier laissée en amont. Savoir relier une preuve numérique (le matériel saisi, ses identifiants) à un enregistrement physique, c'est ça, l'attribution.
