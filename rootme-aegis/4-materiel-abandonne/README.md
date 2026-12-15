# 📝 Write-up — Matériel abandonné (Opération AEGIS)

|  |  |
| --- | --- |
| **CTF / Plateforme** | Root-Me — Opération AEGIS (mission air/4) |
| **Catégorie** | Reverse / Forensics (récupération de fichiers supprimés — ext4) |
| **Difficulté** | — |
| **Date** | déc. 2026 |
| **Flag** | `RM{...}` *(à compléter — adresse:port trouvée dans l'inode <118>)* |

Lien : https://armee-air-espace.challenges.root-me.pro/mission/air/4

## 1. Énoncé

Un boîtier a été trouvé au pied du pylône désigné (carte radio + antenne filaire). Partiellement détruit et « nettoyé », mais le début de sa carte mémoire a pu être copié (`sdcard.img.gz`). Le boîtier recevait ses ordres à distance : retrouver le point de contrôle vers lequel il ouvrait sa liaison, sous la forme `adresse:port`.

## 2. Recon & analyse

Les données utiles ont été supprimées. Le dossier `lost+found` présent mais **vide** est l'indice : des fichiers ont été effacés. On récupère les inodes supprimés avec `debugfs` (`lsdel` + `cat`), au lieu de se limiter à parcourir l'arborescence.

## 3. Résolution

1. Décompresser l'image :
   ```bash
   gunzip sdcard.img.gz
   ```
2. Image corrompue, `mount -o loop` échoue → détecter les partitions avec `kpartx` :
   ```bash
   sudo apt install kpartx
   sudo kpartx -av sdcard.img   # crée /dev/mapper/loop0p1 et loop0p2
   ```
3. Monter les deux partitions :
   ```bash
   sudo mount /dev/mapper/loop0p1 /mnt/p1
   sudo mount /dev/mapper/loop0p2 /mnt/p2
   ```
   - p1 : `.dtb/.dtbo` et `.elf` illisibles (magic number KO, remplis de 0 à l'`xxd`) = fausse piste
   - p2 : système Raspberry Pi
4. Recherche classique sur p2 (`var/log`, `etc/`, dossiers `chatscript` et `ppp` → piste com 4G/5G), puis regex IP :
   ```bash
   grep -RInaE '([0-9]{1,3}\.){3}[0-9]{1,3}' /
   # → seulement des IP locales + un serveur NTP : rien d'exploitable
   ```
5. Déclic : `lost+found` vide ⇒ des fichiers ont été supprimés.
6. Ouvrir la partition système en `debugfs` et lister les inodes supprimés :
   ```bash
   sudo debugfs /dev/mapper/loop0p2
   debugfs:  lsdel   # liste : <115>, <116>, <118>...
   ```
7. Lire les inodes avec `cat` dans `debugfs`. Le fichier `<118>` contient l'`adresse:port` du point de contrôle.

## 4. Exploit & preuves

Rappels outils :
- **kpartx** : mappe les partitions d'une image disque quand `mount -o loop` ne suffit pas.
- **magic number** : premiers octets d'un fichier, lus par `file` (tout ce qui n'est pas reconnu = « data »).
- **dtc** : décompile les device-tree `.dtb/.dtbo` en `.dts` (ici inutile, vides).
- **debugfs** : accès bas niveau à un système ext ; `lsdel` liste les inodes supprimés, `cat <inode>` en lit le contenu.

## 5. Leçon à retenir

Un `lost+found` vide n'est pas vide de sens : il signale des suppressions. Quand le ménage a été fait et que la recherche classique ne donne rien, penser récupération d'inodes supprimés (`debugfs`, `extundelete`) avant d'abandonner — supprimer un fichier ne l'efface pas tant que ses blocs ne sont pas réécrits. Méfiance aussi avec les fichiers « pleins de 0 » : fausse piste posée exprès.
