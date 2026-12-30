# Mount

## Mount NFS

### Installer le client NFS

```bash
sudo apt update
sudo apt install nfs-common
```

### Lister les exports NFS

```bash
showmount -e <serveur>
showmount -e 192.168.1.10
```

`showmount` affiche les partage NFS exportes par le serveur. Cette commande utilise generalement NFSv3.

### Creer le point de montage

```bash
sudo mkdir -p /mnt/nfs
```

### Monter un partage NFS

```bash
sudo mount -t nfs <serveur>:<partage> /mnt/nfs
sudo mount -t nfs 192.168.1.10:/srv/nfs /mnt/nfs
```

Forcer une version NFS :

```bash
sudo mount -t nfs -o vers=3,nolock 192.168.1.10:/srv/nfs /mnt/nfs
sudo mount -t nfs -o vers=4 192.168.1.10:/srv/nfs /mnt/nfs
```

Monter en lecture seule :

```bash
sudo mount -t nfs -o ro 192.168.1.10:/srv/nfs /mnt/nfs
```

### Verifier le montage

```bash
mount | grep nfs
findmnt -t nfs
df -h /mnt/nfs
ls -la /mnt/nfs
```

### Demonter

```bash
sudo umount /mnt/nfs
```

Si le partage est occupe, quitter les processus qui utilisent le repertoire puis recommencer. En dernier recours :

```bash
sudo umount -l /mnt/nfs
```
