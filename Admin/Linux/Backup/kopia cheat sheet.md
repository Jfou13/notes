# Kopia cheat sheet

## Présentation

kopia

## Installation

```bash
curl -s https://kopia.io/signing-key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/kopia-keyring.gpg
apt update
apt install kopia
```

## Paramétrage

## Initialisation du repo

```bash
kopia repository create s3 --bucket host-bucket --access-key {access-key} --secret-access-key {secret-access-key} --endpoint=s3.fr-par.scw.cloud --log-dir /var/backup/kopia/log --content-cache-size-mb 5000 --cache-directory /var/backup/kopia/cache-dir/ --password {password}
```
## Connexion au repo

```bash
kopia repository connect s3 --bucket {{ kopia_bucket_name }} --access-key {{ kopia_access_key }} --secret-access-key {{ kopia_secret_access_key }} --endpoint {{ kopia_endpoint }} --password {{ kopia_endpoint_password }} --log-dir /var/backup/kopia/log --content-cache-size-mb 5000 --cache-directory /var/backup/kopia/cache-dir/ --password {password}
```

## information sur le repo

```bash
kopia repository status
```

### Répertoire de cache et taille

\# cache size and path :

    kopia cache set --content-cache-size-mb 2000 --metadata-cache-size-mb 2000 --cache-directory=/var/backup/kopia-cache

    root@host:~ # kopia cache set --content-cache-size-mb 2000 --metadata-cache-size-mb 2000
    changing content cache size to 2 GB
    changing metadata cache size to 2 GB

### gestion du cache

\# cache info :

    root@host:~ # kopia cache info
    /var/backup/kopia/cache-dir/blob-list: 4 files 1.1 KB (duration: 30s)
    /var/backup/kopia/cache-dir/contents: 15636 files 648.2 MB (soft limit: 5.2 GB, hard limit: none, min sweep age: 10m0s)
    /var/backup/kopia/cache-dir/index-blobs: 205 files 1.1 GB
    /var/backup/kopia/cache-dir/indexes: 43 files 624 MB
    /var/backup/kopia/cache-dir/metadata: 297 files 3.1 GB (soft limit: 5.2 GB, hard limit: none, min sweep age: 24h0m0s)
    /var/backup/kopia/cache-dir/own-writes: 1 files 40 B
    To adjust cache sizes use 'kopia cache set'.
    To clear caches use 'kopia cache clear'.

\# cache help :

``` 
root@host:~ # kopia cache --help

usage: kopia cache <command> [<args> ...]
Commands to manipulate local cache

Flags:
      --[no-]help             Show context-sensitive help (also try --help-long and --help-man).
      --[no-]version          Show application version.
      --log-file=LOG-FILE     Override log file.
      --log-dir="/root/.cache/kopia"  
                              Directory where log files should be written. ($KOPIA_LOG_DIR)
      --log-level=info        Console log level
      --file-log-level=debug  File log level
      --[no-]help-full        Show help for all commands, including hidden
      --config-file="repository.config"  
                              Specify the config file to use ($KOPIA_CONFIG_PATH)
  -p, --password=PASSWORD     Repository password. ($KOPIA_PASSWORD)
      --[no-]persist-credentials  
                              Persist credentials ($KOPIA_PERSIST_CREDENTIALS_ON_CONNECT)
      --[no-]use-keyring      Use Gnome Keyring for storing repository password. ($KOPIA_USE_KEYRING)

Subcommands:
  cache
    clear [<flags>]
    info [<flags>]
    prefetch [<flags>] <object>...
    set [<flags>]
    sync [<flags>]

```

#### Rate limit l'upload de backup

``` 
root@host:~ # kopia repository throttle get
Max Download Speed:            (unlimited)
Max Upload Speed:              (unlimited)
Max Read Requests Per Second:  (unlimited)
Max Write Requests Per Second: (unlimited)
Max List Requests Per Second:  (unlimited)
Max Concurrent Reads:          (unlimited)
Max Concurrent Writes:         (unlimited)

root@host:~ # kopia repository throttle set --upload-bytes-per-second=20000000
Setting max upload speed to 20 MB/s.


root@host:~ # kopia repository throttle get
Max Download Speed:            (unlimited)
Max Upload Speed:              20 MB/s
Max Read Requests Per Second:  (unlimited)
Max Write Requests Per Second: (unlimited)
Max List Requests Per Second:  (unlimited)
Max Concurrent Reads:          (unlimited)
Max Concurrent Writes:         (unlimited)

```

#### Rétention

``` 

kopia policy show --global

Policy for (global):

Retention:
  Annual snapshots:                     3   (defined for this target)
  Monthly snapshots:                   24   (defined for this target)
  Weekly snapshots:                     4   (defined for this target)
  Daily snapshots:                      7   (defined for this target)
  Hourly snapshots:                    48   (defined for this target)
  Latest snapshots:                    10   (defined for this target)
  Ignore identical snapshots:       false   (defined for this target)
```

Ou pour un host particulier (si l'info n'est pas globale, il est spécifié `(defined for this target)` )

    kopia policy show root@host:/var/backup
    [...]
    Compression:
      Compressor:                        zstd   (defined for this target)

## Backup

    root@host:~# kopia snapshot create /var/www

### Voir la taille des backup

    root@host:~ # kopia snapshot list /var/www --storage-stats
    root@host:/var/www
      2024-01-04 11:02:07 CET k{tag} 379.7 GB drwxr-xr-x files:4090760 dirs:622849 new-data:286.8 GB new-files:1615067 new-dirs:598788 compression:0% (latest-6,daily-6)
      2024-01-05 03:00:02 CET k{tag} 379.9 GB drwxr-xr-x files:4091191 dirs:624789 new-data:576.5 MB new-files:4168 new-dirs:6421 compression:0% (latest-5,daily-5)
      2024-01-06 03:00:30 CET k{tag} 380.2 GB drwxr-xr-x files:4096491 dirs:626682 new-data:654.8 MB new-files:5527 new-dirs:10703 compression:0% (latest-4,daily-4)
      2024-01-07 03:00:07 CET k{tag} 380.3 GB drwxr-xr-x files:4097809 dirs:628347 new-data:242.2 MB new-files:2522 new-dirs:5761 compression:0% (latest-3,hourly-3,daily-3)
      2024-01-08 03:00:26 CET k{tag} 380.2 GB drwxr-xr-x files:4096440 dirs:628755 new-data:237.1 MB new-files:2590 new-dirs:5055 compression:0% (latest-2,hourly-2,daily-2)
      2024-01-09 03:00:01 CET k{tag} 379.5 GB drwxr-xr-x files:4090608 dirs:626350 new-data:653.1 MB new-files:5046 new-dirs:24922 compression:0% (latest-1,hourly-1,daily-1,weekly-1,monthly-1,annual-1)

On peut voir que le premier snap est du full et que le reste est de
l'incrementail :
<https://kopia.io/docs/getting-started/#creating-initial-snapshot>  
On peut également comparer les diff entre deux snap :

    kopia diff k{tag1} k{tag2}

## Restore

### Comment restaurer sur le même serveur

Sans UI

récupérer un id de snapshot avec la commande `kopia snap ls` et lancer
la commande suivante :

    kopia mount k{tag} /mnt/temp_folder/

Une fois dans le dossier, vous pourrez récupérer vos fichiers.

### Comment restaurer sur un autre serveur

Si un vm est destroy par exemple et qu'il faut restaurer ses données. Je pars du principe qu'on va créer un nouveau serveur, il va donc falloir l'ajouter sur le repository kopia, et regarder les id snap de toute les machines, pour monter celui qui nous interresse.  
1 - monter le repo :

``` bash
kopia repository connect s3 --bucket <host-bucket> --access-key <access-key> --secret-access-key <secret-access-key> --endpoint=s3.fr-par.scw.cloud --content-cache-size-mb 5000 --password <pass>
```

2 - chercher son id de snap :

``` bash
kopia snap ls --all

root@host:/var/backup
[...]
  2024-09-20 05:00:06 CEST k{tag} 2.4 GB drwxr-xr-x files:171 dirs:3 (latest-1,hourly-1,daily-1,weekly-1,monthly-1,annual-1)
```

2 - mount et copie :

``` bash
kopia mount k{tag}

Mounted 'k{tag}' on /tmp/user/76597/kopia-mount2303010977
HINT: Pass --browse to automatically open file browser.

cd /tmp/user/76597/kopia-mount2303010977
```

d'ici, on peut faire du `cp`, `rsync`

## Voir les stat du repo

    # kopia content stats
    Count: 4985799
    Total Bytes: 496.9 GB
    Total Packed: 496.1 GB (compression 0.2%)
    By Method:
      (uncompressed)         count: 4150151 size: 495.4 GB
      zstd-fastest           count: 835648 size: 1.5 GB packed: 509 MB compression: 66.0%
    Average: 99.7 KB
    Histogram:
    
            0 between 0 B and 10 B (total 0 B)
         9048 between 10 B and 100 B (total 670.8 KB)
      1108335 between 100 B and 1 KB (total 407.4 MB)
      2721730 between 1 KB and 10 KB (total 17.4 GB)
       649552 between 10 KB and 100 KB (total 29.6 GB)
       366893 between 100 KB and 1 MB (total 114.1 GB)
       130241 between 1 MB and 10 MB (total 334.5 GB)
            0 between 10 MB and 100 MB (total 0 B)

## ajouter de la compression

``` 
kopia policy set --global --compression=zstd

# kopia policy show --global --json | jq .compression
{
  "compressorName": "zstd"
}

kopia content stats

Total Bytes: 19.2 GB
Total Packed: 18.7 GB (compression 2.2%)
By Method:
  (uncompressed)         count: 93712 size: 18.7 GB
  zstd-fastest           count: 22825 size: 41.1 MB packed: 13.1 MB compression: 68.0%
  zstd                   count: 483 size: 444.5 MB packed: 47.2 MB compression: 89.4%


```

<https://kopia.io/docs/faqs/#how-do-i-enable-compression>

## Tips

Avoir les un bash-completion sur kopia

    echo 'eval "$(kopia --completion-script-bash)"' >> .bashrc

## Visualisation des logs

    kopia logs show

## Voir la durée d'un snap

On cherche dans le json les info `startTime` et `endTime`

``` 
kopia snap ls --json | jq 

    "startTime": "2024-10-11T01:00:02.613630092Z",
    "endTime": "2024-10-11T01:44:57.13707948Z",

```

## en cas d'error sur un snap

On recupère l'id sur lequel il y a une érreur

    kopia snap ls | grep error

On vérifie dans l'id ce qui est en erreur

    kopia show k{tag} | grep "no such file or directory"

ou plus simple

``` bash
kopia snap ls | tail -n1 | awk '{print $4}' | xargs kopia show | grep "no such file or directory"
```

Il peut s'agir d'un fichier qui n'est plus présent dans un cache, dans ce cas, vous pouvez relancer le backup avec la commande `kopia snap create /var/www` par exemple

``` bash
kopia snap ls --json | jq | grep errors -A 4
```

## Voir les information concernant la maintenance du repo

``` bash
kopia maintenance info
```

## Commandes vu sur internet qui pourront être utile pour de la maintenance

``` bash
kopia cache clear
kopia maintenance run

kopia maintenance run --full
kopia repository repair
kopia repository repair --recover-format=yes
kopia snapshot fix invalid-files
kopia snapshot fix invalid-files --commit
```

## faire une recherche sur les snap en json en utilisant jq pour recupérer que certaines informations

``` bash
kopia snap ls --json | jq '.[] | select(.source.host == "host" and (.startTime | startswith("2024-10-16")))'
```

``` bash
kopia snap ls --json | jq '.[] | select(.source.host == "host" and .rootEntry.obj == "k{tag}")'
```

Les informations de date sont renvoyées avec 2h de décallage. Si le job commence via une cron le 2024-10-16 à 1h, il y aura dans le retour "2024-10-15T23:00:15.450422883Z"  

``` bash
_host=host; _obj=k{tag}; kopia snap ls --json | jq --arg _host $_host --arg _obj "$_obj" '.[] | select(.source.host == $_host and .rootEntry.obj == $_obj)'

_host=host; _obj=k{tag}; kopia snap ls --json | jq --arg _host $_host --arg _obj "$_obj" '.[] | select(.source.host == $_host and .rootEntry.obj == $_obj)'
{
  "id": "{id}",
  "source": {
[...]
```

Récupérer le dernier job en json

``` bash
_last_obj=`kopia snap ls | tail -n1 | awk '{print $4}'`;kopia snap ls --json | jq --arg _host $HOSTNAME --arg _last_obj "$_last_obj" '.[] | select(.source.host == $_host and .rootEntry.obj == $_last_obj)'
```

ou si plusieurs type de snap

``` bash
for i in `kopia snap ls | grep $(date -I) |awk '{print $4}'`; do _last_obj=$i; kopia snap ls --json | jq --arg _host $HOSTNAME --arg _last_obj "$_last_obj" '.[] | select(.source.host == $_host and .rootEntry.obj == $_last_obj)'; done
```

ou si on a l'id du job 

```bash
kopia snap ls --all --json | jq --arg _last_obj "k{tag}" '.[] | select(.rootEntry.obj == $_last_obj)'

_id=k{tag}; kopia snap ls --all --json | jq --arg _last_obj "$_id" '.[] | select(.rootEntry.obj == $_last_obj)'
```

## Migrer les snap d'une machine sur un autre bucket
 - faire un nouvaeu bucket sur scaleway ou un autre s3
 - faire un backup de la configuration du repo actuelle
```bash
cp ~/.config/kopia/repository.config ~/.config/kopia/old_repository.config
```
- initier le nouveau bucket sur la vm 
```bash
kopia repository create s3 --bucket mon_nouveau_bucket --access-key <access-key> --secret-access-key <secret-access-key> --endpoint=s3.fr-par.scw.cloud --content-cache-size-mb 5000 --password <pass>
```
- lancer la migration
```bash
kopia snap migrate --source-config="/root/.config/kopia/old_repository.config" --sources="user@host:/home/user"   
Enter password to open repository: 

migrating snapshot of user@host:/home/user at 2024-09-27 11:34:15 CEST

```

## delete d'un snap

```bash
kopia snapshot delete k{tag} --config-file=".config/kopia/old_repository.config" --delete
```
