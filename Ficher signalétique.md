- Rechercher les acteurs dans le domaine du backup dans les entreprises
- Pour chaque acteur principal (validation de l'enseignant)
	- Faire un fiche signalétique qui doit comprendre au min les caractéristiques suivantes :
		- Les points positifs
		- Les points négatifs
		- Le prix
		- Sur quelle plateforme / OS
		- Version évaluation disponible ?

---
## Backup solutions
SRC : https://opensource.com/article/19/3/backup-solutions
SRC2 : https://www.easeus.com/backup-recovery/open-source-backup-software.html
SRC3 : https://www.cyberciti.biz/open-source/awesome-backup-software-for-linux-unix-osx-windows-systems/

1. BorgBackup
2. UrBackup - **Choisi**
3. Casync
4. Syncthing
5. **Duplicati - ~~Choisi~~**
6. Dirvish
7. Bacula
8. BackupPC
9. Amanda Network Backup
10. Back in Time
11. Timeshift
12. Kup
13. Clonezilla
14. Cobian Backup
15. Bareos - Used in MAS1.X

---

#### Bacula – Client/server backup tool for heterogeneous networks
```
Operating System : Cross-platform
Backup Levels : Full, incremantal and consolidation
Data format : Custom but fully open
Autochargers : Yes
Backup media : Tape/Disk/DVD
Encryption datastream : Yes
Database support : MSSQL/PostgreSQL/Oracle
Backup span multiple volumes : Yes
VSS : Yes
Licence : Affero General Public Licence v3.0
Download url : barcula.org
```
Potentiellement assez compliqué selon retours années précedentes

#### Amanda – Another good client/server backup tool
Acronyme pour Advanced Maryland Automatic Netowrk Disk Archiver.
```
Operating System : Cross-platform
Backup Levels : Full, incremantal and consolidation
Data format : Open
Autochargers : Yes
Backup media : Tape/Disk/DVD
Encryption datastream : Yes
Database support : MSSQL/Oracle
Backup span multiple volumes : Yes
VSS : Yes
Licence : GPL,LGPL,Apache,Amanda Licence
Download url : amanda.org
```

#### Backuppc – High-performance client/server tool
```
Operating System : Linux and Windows
Backup Levels : Full, incremantal (rsync+hard link and pooling scheme)
Data format : Open
Autochargers : N/A
Backup media : Disk/Raid storage
Encryption datastream : Yes
Database support : Yes with custome shell scripts
Backup span multiple volumes : ?
VSS : Yes
Licence : GPL
Download url : backuppc.sourceforge.net
```



