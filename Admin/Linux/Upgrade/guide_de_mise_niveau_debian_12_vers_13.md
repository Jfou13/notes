# Guide de mise à niveau : Debian 12 (Bookworm) vers Debian 13 (Trixie)

Ce document décrit la procédure complète en ligne de commande pour mettre à niveau un serveur **Debian 12 (Bookworm)** vers **Debian 13 (Trixie)**.

> **⚠️ Avertissement important (Sauvegarde obligatoire)**
> Effectuez toujours une sauvegarde complète de vos données critiques, bases de données et fichiers de configuration (`/etc`) avant de lancer une mise à niveau majeure. Si vous êtes sur un VPS ou une machine virtuelle, créez un snapshot.

> **💡 Conseil SSH**
> Exécutez cette procédure dans une session `screen` ou `tmux` afin d'éviter qu'une coupure réseau ne corrompe la mise à niveau en plein milieu.

---

## 1. Préparer et mettre à jour Debian 12

Assurez-vous que votre système actuel est entièrement à jour et propre avant de changer de version.

### Mettre à jour tous les paquets actuels
```bash
sudo apt update
sudo apt upgrade -y
sudo apt full-upgrade -y
```
*Vérification :* Les commandes se terminent sans erreur et affichent `0 mis à jour, 0 nouvellement installés`.

### Nettoyer les paquets obsolètes et le cache
```bash
sudo apt --purge autoremove -y
sudo apt autoclean
```
*Vérification :* Aucun paquet inutile n'est signalé comme restant.

### Vérifier l'état des paquets
Vérifiez qu'il n'y a aucun paquet cassé ou bloqué en « hold » :
```bash
sudo dpkg --audit
sudo apt-mark showhold
```
*Vérification :* Ces deux commandes ne doivent rien retourner. Si un paquet est en `hold`, débloquez-le avec :
```bash
sudo apt-mark unhold <nom_du_paquet>
```

### Redémarrer le serveur
Chargez le dernier noyau de Debian 12 :
```bash
sudo reboot
```

---

## 2. Basculer les dépôts vers Debian 13 (Trixie)

### Sauvegarder les fichiers de sources actuels
```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo cp -r /etc/apt/sources.list.d /etc/apt/sources.list.d.bak
```
*Vérification :* Les fichiers `.bak` sont présents via `ls /etc/apt/*.bak`.

### Remplacer `bookworm` par `trixie`
```bash
sudo sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
sudo sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*.list
```

*(Optionnel)* Si vous utilisez le nouveau format `.sources` de Debian, exécutez également :
```bash
sudo sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*.sources
```

*Vérification :* La commande suivante ne doit plus rien retourner (hors fichiers `.bak`) :
```bash
grep -r "bookworm" /etc/apt/sources.list*
```

---

## 3. Lancer la mise à niveau

Debian recommande une mise à niveau en deux temps pour éviter les conflits de dépendances.

### Recharger la liste des paquets
```bash
sudo apt update
```
*Vérification :* Les dépôts pointent vers `trixie` sans erreur 404 ni erreur de clé GPG.

### Mise à niveau minimale
Effectuez d'abord la mise à niveau sans supprimer ni installer de nouveaux paquets majeurs :
```bash
sudo apt upgrade --without-new-pkgs
```
> *Note :* Si le système vous demande si vous voulez garder ou remplacer un fichier de configuration modifié, lisez attentivement. En général, conserver votre configuration locale est plus sûr pour un serveur en production.

### Mise à niveau complète
```bash
sudo apt full-upgrade
```
*Vérification :* L'opération peut prendre plusieurs minutes selon les performances du serveur. Elle doit se terminer proprement et vous rendre la main sur le terminal.

---

## 4. Finaliser et nettoyer

### Redémarrer le serveur
Démarrez sur le nouveau noyau de Debian 13 :
```bash
sudo reboot
```

### Vérifier la nouvelle version de Debian
```bash
cat /etc/debian_version
lsb_release -a
```
*Vérification :* La sortie doit indiquer la version `13.x` et le nom de code `trixie`.

### Nettoyer les anciens paquets devenus inutiles
```bash
sudo apt --purge autoremove -y
sudo apt autoclean
```
*Vérification :* L'espace disque est libéré et aucun paquet orphelin ne reste installé.