# Checklist Post-shell

```
1. Contexte    : id, hostname, cat /etc/os-release, uname -a
2. Droits      : sudo -l, find / -perm -4000 -type f 2>/dev/null, getcap -r / 2>/dev/null
3. Inventaire  : rpm -qa | sort -d /tmp/pkgs   (ou dpkg -l)
4. Services    : ps auxww, ss -tulpn, systemctl list-units --type=service
5. Fichiers    : crontab -l, ls -la /etc/cron*, /etc/passwd, /etc/shadow (lisible ?)
6. Automatisé  : linpeas.sh, linux-exploit-suggester.sh
7. Manuel      : croiser les versions avec searchsploit + advisories, VALIDER les prérequis
8. Exploitation: PoC → nouveau shell root → vérifier (`id`, `cat /root/root.txt`)
```

# Checklist post-shell Linux (Debian / Ubuntu & RHEL / CentOS / Fedora)

## 0. Stabiliser le shell
```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'   # puis Ctrl-Z
stty raw -echo; fg; export TERM=xterm; stty rows 50 cols 200
mkdir -p /tmp/e && cd /tmp/e
{ echo "START $(date -Is)"; id; hostname; } | tee timeline.txt
```

## 1. Contexte
```bash
id; groups; echo $PATH; umask
cat /etc/os-release; hostname
uname -a; cat /proc/version
cat /proc/self/status | grep -i cap
ls -la /.dockerenv 2>/dev/null; cat /proc/1/cgroup
```
- Famille + version de distro -> commandes d'inventaire à utiliser
- **Date de build du kernel = delta de patch** (tout ce qui est sorti après est absent)
- Groupes à repérer : docker, lxd, disk, adm, shadow, sudo, wheel, video

## 2. Droits : sudo
```bash
sudo -n -l 2>&1
sudo -V | head -1
cat /etc/sudoers 2>/dev/null; ls -l /etc/sudoers.d/ 2>/dev/null
```
- Règle NOPASSWD sur un binaire -> GTFOBins
- `env_keep` avec LD_PRELOAD / LD_LIBRARY_PATH -> injection
- Version de sudo -> CVE d'élévation connues sur cette version
- `sudoedit` / `chroot` / `-h` : lire la version avant de tenter

## 3. Droits : SUID, SGID, capabilities
```bash
find / -type f \( -perm -4000 -o -perm -2000 \) -ls 2>/dev/null
getcap -r / 2>/dev/null
```
- SUID standard -> GTFOBins
- SUID « maison » (pas dans un dépôt) -> `strings`, `ltrace`, reverser
- `cap_setuid` / `cap_setgid` -> root immédiat
- `cap_dac_read_search` -> lecture de fichiers protégés
- `cap_sys_ptrace` / `cap_sys_admin` -> ptrace / montage
- Vérifier que /tmp n'est pas `noexec` avant de compiler un exploit

## 4. Inventaire paquets + delta de correctifs (le cœur)
```bash
# --- RHEL / CentOS / Fedora ---
rpm -qa | sort
rpm -qi <pkg>; rpm -ql <pkg>; rpm -qf /chemin/fichier
rpm -q --changelog <pkg> | grep -i cve     # vide = correctif absent
rpm -qa --last | head -20
dnf updateinfo list security 2>&1

# --- Debian / Ubuntu ---
dpkg -l | awk '/^ii/{print $2, $3}'
dpkg -s <pkg>; dpkg -L <pkg>; dpkg -S /chemin/fichier
zgrep -i cve /usr/share/doc/<pkg>/changelog.Debian.gz 2>/dev/null
ls -lt /var/lib/dpkg/info/ | head
apt-get -s upgrade 2>/dev/null | grep -i security
```
- Composer une liste de versions -> croiser avec `searchsploit`, NVD, advisories éditeur
- **RHEL/CentOS rétroporte : le numéro ne prouve rien, le changelog fait foi**
- Debian : le suffixe (`+deb12u3`) porte le correctif
- Priorité : sudo, libc, openssl, kernel, dbus, services réseau, services d'authentification

## 5. Processus, services, tâches planifiées
```bash
ps auxww --forest
for f in /proc/*/cmdline; do tr '\0' ' ' < $f 2>/dev/null; echo; done
ss -tulpen
systemctl list-units --type=service --state=running 2>/dev/null
systemctl list-timers --all 2>/dev/null
crontab -l 2>/dev/null; cat /etc/crontab /etc/cron.d/* 2>/dev/null
ls -la /etc/cron.hourly /etc/cron.daily /var/spool/cron/* 2>/dev/null
atq 2>/dev/null
```
- Un processus root avec un chemin de binaire inscriptible -> remplacement
- Arguments de ligne de commande contenant un mot de passe
- Service en écoute sur 127.0.0.1 -> piste de pivot / service non authentifié
- **pspy64** révèle les commandes root sans être root (cron/timers invisibles sinon)
```bash
./pspy64 -pf -i 1000 | tee pspy.txt
```
- Vecteurs cron : script inscriptible, répertoire parent inscriptible, PATH relatif, wildcard, chemin non quoté

## 6. Fichiers : inscriptibles, secrets, montages
```bash
find / -writable -type f 2>/dev/null | grep -vE '^/(proc|sys|dev|run)'
find / -writable -type d 2>/dev/null | grep -vE '^/(proc|sys|dev|run)'
cat /etc/shadow 2>/dev/null
cat ~/.bash_history /home/*/.bash_history 2>/dev/null | tail -100
grep -rniE 'pass(word)?|secret|token|api[_-]?key' /opt /srv /var/www /home 2>/dev/null | head -40
find / -name 'id_rsa' -o -name 'id_ed25519' -o -name '*.pem' -o -name '*.kdbx' 2>/dev/null
find / -name '*.bak' -o -name '*.old' -o -name '*.sql' -o -name '*.conf' 2>/dev/null | head -40
find / -type d -name '.git' 2>/dev/null
for f in /proc/*/environ; do tr '\0' '\n' < $f 2>/dev/null | grep -iE 'pass|key|token'; done
mount; cat /proc/mounts; cat /etc/fstab 2>/dev/null; cat /etc/exports 2>/dev/null
```
- `/etc/passwd` inscriptible -> ajouter un uid 0
- Fichier de config d'un service root inscriptible -> exécution au redémarrage
- Historique shell -> mots de passe, noms d'hôtes, chemins
- NFS `no_root_squash` / `rw` -> root depuis ta machine
- Log inscriptible + logrotate -> wildcard
- Clés SSH privées -> réutilisation ailleurs

## 7. Réseau et pivot
```bash
ip a; ip route; arp -a; cat /etc/resolv.conf; cat /etc/hosts
ss -tulpen                      # services locaux
```
- Services écoute locale non exposés externement -> constat de segmentation + piste
- Identifier les réseaux joignables (second NIC, tunnel, VPN)

## 8. Bugs nommés à tester systématiquement (un par commande)
| Bug / mécanisme | Vérification | Condition d'exploitabilité |
|---|---|---|
| Binaire SUID | `find / -perm -4000` | doit être dans un dépôt ou exécuté en root |
| Capabilities | `getcap -r /` | cap_setuid / cap_dac_read_search |
| Sudo vulnérable | `sudo -V` | comparer au build corrigé |
| Kernel | `uname -r` | comparer à la version corrigée de la branche |
| glibc | `ldd --version` | comparer à la version corrigée |
| Service D-Bus / polkit | `rpm -q` / `dpkg -s` + changelog | binaire SUID ou démon joignable |
| OpenSSH | `ssh -V` | pertinent surtout en accès réseau |

- **Vérifier le prérequis AVANT de lancer le PoC** (SUID présent ? service actif ? version exacte ?)
- Un PoC qui échoue = prérequis à vérifier, pas « cible non vulnérable »
- Un PoC instable se retente plusieurs fois (attaques temporelles, races, timing)

## 9. Outillage automatisé (en dernier, pistes pas preuves)
```bash
linpeas.sh | tee linpeas.txt        # lire les lignes 95% puis 95%+ confidence
lse.sh -l2 | tee lse.txt
linux-exploit-suggester-2.pl | tee les.txt
pspy64 -pf -i 1000 | tee pspy.txt
./traitor -a 2>/dev/null | tee traitor.txt
```
- Corroborer CHAQUE ligne pertinente à la main (changelog, version, prérequis)
- Les scanners produisent des faux positifs : ne pas écrire un constat sur leur seule foi

## 10. Post-exploitation (à documenter, pas à modifier)
```bash
id; ls -la /root /root/.ssh 2>/dev/null
cat /etc/shadow
cat /root/.bash_history 2>/dev/null
crontab -l; ls -l /etc/cron.d; cat /etc/rc.local 2>/dev/null
ls -la /root/.ssh/authorized_keys 2>/dev/null
echo "PRIVESC $(date -Is)" >> /tmp/e/timeline.txt
```
- Récupérer les preuves demandées (flag, fichier de config, hash)
- Documenter les persistances déjà présentes sur la machine
- Nettoyer tes outils de /tmp (garder le dossier de notes)

---

## Ordre de rendement (lasse de lecture de ta sortie)
1. `id` -> groupes docker / lxd / disk / adm / shadow
2. `sudo -n -l` -> NOPASSWD -> GTFOBins
3. SUID / capabilities
4. Cron ou service lancé par root et inscriptible
5. shadow / secrets / historique
6. Versions -> CVE + prérequis vérifiés
7. Réseau et services internes
8. Montages NFS / conteneurs

## Réflexes d'examen / rapport
- `notes.md` : commande + sortie horodatée + constat + recommandation
- Distinguer fait, hypothèse et faux positif écarté
- Justifier pourquoi un chemin d'exploitation a été écarté
- Objectif de temps : hypothèse de privesc formulée après les phases 1–4
