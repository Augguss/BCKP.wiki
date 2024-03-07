### Test Veam
[Source Veeam Community](https://www.veeam.com/virtual-machine-backup-solution-free-download.html?ad=downloads)

---
### UrBackup

[Source](https://www.urbackup.org/)

#### Schéma Intermediaire

![](assets/20240222_134358.jpg)

#### Tests 

Accès : localhost:55414
##### Install

Dossier crée dans C:\UrBackup
Modifié dans les settings
![](Pasted%20image%2020240208084245.png)

Ignorer ce dossier dans le firewall
![](Pasted%20image%2020240208084647.png)

commande erreur
![](Pasted%20image%2020240208084727.png)

Setup serveur semble Ok

---

Data User : Sauvegarde Fichiers, chemin réseau
Data Serveur : Sauvegarde Image

A définir chemins et intervale dans les settings du client

---

Ajout Rôle ADDS, domaine : bckp.local, promote to DC
Add Cli1 to domaine

---

Créer arborescence et users

- 1 serveur Web 10Go (debian) - Sauvegarde Image
- 1 serveur AD 40Go (windows serveur) - Sauvegarde Image
- 1 serveur de fichier qui contient - Sauvegarde Fichiers
    -  des communs pour les 4 secteurs de l'entreprise (10 go par secteurs):
        - Direction 
        - RH
        - Production
        - Recherche
    -  des répertoires personnelles pour les 100 employés (5go par employés) - Sauvegarde Fichiers

VM Create : 
- SRV Web
- SRV AD : OK
- SRV Fichiers : OK
	- Direction, RH, Production, Recherche
	- Perso
D:\DATA\DEPARTEMENTS

https://www.urbackup.org/

#### SRV Web
```
# Default page of apache
cpnv@srv-web:/var/www/html$ sudo nano index.html

```

## Binary Linux client (command line only; with auto-update; x86/AMD64/ARMv6+/ARM64)

_Only this Linux client is auto-updated from the UrBackup server_

[UrBackup Client 2.5.25 for Linux](https://hndl.urbackup.org/Client/2.5.25/UrBackup%20Client%20Linux%202.5.25.sh)

Install with:

```shell
TF=$(mktemp) && wget "https://hndl.urbackup.org/Client/2.5.25/UrBackup%20Client%20Linux%202.5.25.sh" -O $TF && sudo sh $TF; rm -f $TF
```

The installer includes a glibc, libstdc++ (static) x86_64 build, and completely static Android NDK builds (bionic libc, LLVM libc++) for x86, x86_64, ARMv6+, ARM64. On x86_64 it will try to use the glibc build first and fall back to the Android NDK build if that does not work.

---

Output 

```
cpnv@srv-web:~$ TF=$(mktemp) && wget "https://hndl.urbackup.org/Client/2.5.25/UrBackup%20Client%20Linux%202.5.25.sh" -O $TF && sudo sh $TF; rm -f $TF
--2024-02-22 04:40:52--  https://hndl.urbackup.org/Client/2.5.25/UrBackup%20Client%20Linux%202.5.25.sh
Resolving hndl.urbackup.org (hndl.urbackup.org)... 198.58.118.162, 2600:3c00::f03c:91ff:fec8:ecf6
Connecting to hndl.urbackup.org (hndl.urbackup.org)|198.58.118.162|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 26175201 (25M) [application/octet-stream]
Saving to: ‘/tmp/tmp.pfhpV5ePor’

/tmp/tmp.pfhpV5ePor           100%[=================================================>]  24.96M   904KB/s    in 29s

2024-02-22 04:41:22 (891 KB/s) - ‘/tmp/tmp.pfhpV5ePor’ saved [26175201/26175201]

[sudo] password for cpnv:
Verifying archive integrity... All good.
Uncompressing UrBackup Client Installer for Linux  100%
Installation of UrBackup Client 2.5.25 to /usr/local ... Proceed ? [Y/n]
Y
Uncompressing install data...
Detected Debian \(derivative\) system
Detected systemd
Detected architecture x86_64-linux-glibc
Installed daemon configuration at /etc/default/urbackupclient...
Info: Restoring from web interface is disabled per default. Enable by modifying /etc/default/urbackupclient.
Installing systemd unit...
Cannot find systemd unit dir. Assuming /usr/lib/systemd/system
Created symlink /etc/systemd/system/multi-user.target.wants/urbackupclientbackend.service → /lib/systemd/system/urbackupclientbackend.service.
Starting UrBackup Client service...
Successfully started client service. Installation complete.
+Detected Debian stable. Dattobd supported
-Detected no btrfs filesystem
-LVM not installed
+dmsetup present
Please select the snapshot mechanism to be used for backups:
1) dattobd volume snapshot kernel module from https://github.com/datto/dattobd (supports image backups and changed block tracking)
4) Linux device mapper based snapshots (supports image backups and changed block tracking)
5) Use no snapshot mechanism. Files will be backed up without creating snapshots of them. Images backups will be not supported.
Enter choice (number 1-5, then enter): 1
Configured dattobd. Please install dattobd following the instructions at https://github.com/datto/dattobd
Configured snapshot mechanism via /usr/local/etc/urbackup/snapshot.cfg
cpnv@srv-web:~$
```

---

urbackupclientctl add-backupdir -d /var/www/html

![](assets/Pasted%20image%2020240307160113.png)