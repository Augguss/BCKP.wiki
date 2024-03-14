# Cahier des Charges
## Situation :

Vous êtes mandaté pour mettre en place une politique de backup à l’aide du logiciel choisi dans la liste (travail de groupe) au sein de l'informatique d'une PME d'environ 100 employés et vous proposez le matériel à acquérir pour réaliser ces sauvegardes.

Dans cet environnement réseau, il faudra sauvegarder :

- 30 postes nomades (PC Portable) avec des données dessus (5 Go par postes);
- 1 serveur Web 10Go (debian) 
- 1 serveur AD 40Go (windows serveur)
- 1 serveur de fichier qui contient :
    -  des communs pour les 4 secteurs de l'entreprise (10 go par secteurs):
        - Direction
        - RH
        - Production
        - Recherche
    -  des répertoires personnelles pour les 100 employés (5go par employés)

## Consignes :
- Vous avez 6 semaines pour faire ce travail (sans compter les vacances scolaires)
- Travail individuel
### Consignes Rapport 
- Vous devez rendre un rapport avec au minimum (1/3):
    - Présentation de la solution (logiciel)
    - Une analyse de la situation  
        - Politique de Backup, planification des backups  
        - Taille mémoire
    - Une justification du matériel  
    - Implémentation (uniquement POC)  
    - Coût
    - L'utilisation d'un cloud partielle, total ou pas du tout
    - Conclusion
### Consignes POC
- Vous devrez présenter au professeur un POC (1/3)
    - La structure du test (Schéma)
    - Un test de sauvegarde et de restauration de au minimum :
        - un poste nomade  
            - Si le système le permet la sauvegarde doit être faite à chaud
        - un répertoire du serveur de fichier
        - Le serveur web
### Consignes Présentation
- Vous aurez une présentation oral (semaine 8) devant la classe (1/3)  
    - 10-15min de présentation
    - 10 min de questions
    - Contenu:
        - Présentation de la solution, des points positifs et négatifs
        - Présentation de l'analyse, du matériel et des coûts
        - Retour sur le POC
        - Conclusion
        - La présentation ne contiendra pas de test pratique

---
#### Consignes Rapport  Todo
- Vous devez rendre un rapport avec au minimum (1/3):
    - Présentation de la solution (logiciel) : OK
    - Une analyse de la situation  
        - Politique de Backup, planification des backups  : OK
        - Taille mémoire :
    - Une justification du matériel : 
    - Implémentation (uniquement POC)  
    - Coût
    - L'utilisation d'un cloud partielle, total ou pas du tout
    - Conclusion

# Rapport de mise en service - DGS
## Présentation de la solution (logiciel)

### Qu'est-ce que UrBackup ?

UrBackup est un système de sauvegarde client/serveur Open Source facile à installer, qui, grâce à une combinaison de sauvegardes d'images et de fichiers, assure à la fois la sécurité des données et un temps de restauration rapide.
- Les sauvegardes de fichiers et d'images sont effectuées pendant que le système fonctionne sans interrompre les processus en cours.
- UrBackup surveille également en permanence les dossiers que vous souhaitez sauvegarder afin de trouver rapidement les différences avec les sauvegardes précédentes. C'est pourquoi les sauvegardes incrémentielles de fichiers sont très rapides.
- Vos fichiers peuvent être restaurés via l'interface web, via le client ou l'explorateur Windows, tandis que les sauvegardes de volumes de disques peuvent être restaurées à l'aide d'une clé USB amorçable (restauration "bare metal").
- Une interface web facilite la mise en place de votre propre serveur de sauvegarde. Pour une impression rapide, veuillez regarder les captures d'écran ici.

D'après leur site web, il existe actuellement plus de 21 000 instances de serveur UrBackup en cours d'exécution (avec mise à jour automatique activée), certaines instances ayant des centaines de clients actifs.

D'autres points forts qu'ils mettent en avant sur leur site web. 
![](assets/Pasted%20image%2020240307125325.png)
#### Sources
[Source logiciel](https://www.urbackup.org/)
[Site Web Officiel](https://www.urbackup.org/)
## Une analyse de la situation

### Politique de Backup, planification des backups

![](20240201_093910.jpg)
### Plan de backups
#### Données initiales
| Nombre d'éléments | Données par machine | Total données |
| ---- | ---- | ---- |
| 30 PC Portables | 5Go | 150 Go |
| 1 SRV Web | 10 Go | 10 Go |
| 1 SRV AD | 40 Go | 40 Go |
| 1 SRV Fichiers \| 4 dossiers | 10 Go | 40 Go |
| 1 SRV Fichiers \| 100 Perso user | 5 Go | 500 Go |
- Données "Serveur" : 50 Go
- Données "User" : 690 Go

Estimation taille de backup nécessaire : (50+690) * 5 = 3700 Go ~

Plan sur une année : 
- 1er Janvier : Backup complet des Data User et Serveur sur bande
- Peut être gardé aussi longtemps que voulu car externe aux serveurs
- En cas de ransomware ou autre virus qui détruit le réseau, bonne chose d'avoir une sauvegarde externe

Plan sur un mois : 
- 3 backups complets des données user, le dimanche de chaque semaine
- 1 complet des données serveur chaque fin de mois

Plan par semaine : 
- 1 backup complet le dimanche de chaque semaine
- Pas de backup data serveur

### Taille mémoire

## Une justification du matériel

Le serveur choisi en tant que serveur de backup est le PowerEdge R740 de chez Dell
Lien : https://www.dell.com/fr-fr/shop/cty/pdp/spd/poweredge-r740/per7403r

![](assets/Pasted%20image%2020240309212841.png)

Il offre une architecture évolutive, avec la capacité de prendre en charge un grand nombre de disques durs,  ce qui permet de stocker une quantité importante de données de sauvegarde. Avec le format 2U il est également adapté a un espace plus limité.

Le RAID est pris en charge, il a également des options de connectivité externes pour un éventuel NAS. Sa capacité de traitement élevée et sa mémoire extensible permettent également d'exécuter efficacement des tâches de sauvegarde intensives et de gérer des charges de travail simultanées sans compromettre les performances du système.

En résumé, j'ai choisi le PowerEdge R740 de Dell pour sa combinaison de performances élevées, de capacité de stockage étendue et son prix plutôt raisonnable d'environ 3500 CHF initial. Cela devrait convenir pour les besoins de l'entreprise pour son système de backup.

![](assets/Pasted%20image%2020240314104037.png)
## Implémentation (uniquement POC)

- Vous devrez présenter au professeur un POC (1/3)
    - La structure du test
    - Un test de sauvegarde et de restauration de au minimum :
        - un poste nomade  
            - Si le système le permet la sauvegarde doit être faite à chaud
        - un répertoire du serveur de fichier
        - Le serveur web
        - Décrire POC, comment a été fait
### Structure de test - Schéma

![](assets/20240229_102729.jpg)
### Sauvegarde est restauration

Pour la sauvegarde ça ce passe sur le serveur de backup, l'interface ce présente comme ceci

![](assets/Pasted%20image%2020240314105833.png)
On peut voir que le statut de tout les clients pour la sauvegarde de fichiers et de l'image est en "OK".

Menu des sauvegardes
![](assets/Pasted%20image%2020240314105933.png)

##### Restauration fichiers

![](assets/Pasted%20image%2020240314105947.png)

Si on va sur un dossier, on peut directement restaurer un fichier à chaud si il a été supprimé.

![](assets/Pasted%20image%2020240314110050.png)

##### Restauration image

Pour la restauration image, il faut aller chercher l'iso "UrBackup Restore CD" sur le site de UrBackup
Lien : https://www.urbackup.org/

![](assets/Pasted%20image%2020240314110413.png)

On lance une nouvelle machine virtuelle avec cet iso et on arrive sur ce menu.

![](assets/Pasted%20image%2020240314110334.png)

![](assets/Pasted%20image%2020240314110545.png)

Après une petite configuration, pour la plupart automatique si on est sur le même réseau, on peut choisir quel client et image on souhaite restaurer
Il est préférable d'avoir un DHCP pour faire ceci car il ira chercher une IP temporairement pour la "machine" de restore, autrement il faut la configurer manuellement.

![](assets/Pasted%20image%2020240314110611.png)

Après ça il nous donne un résumé de ce que on va lancer, puis le restore commence

![](assets/Pasted%20image%2020240314110849.png)

Une fois terminé on reboot la machine, et on peut accéder a notre machine Windows/Linux restaurée.

## Coût

Comme mentionné au début du document, Ur Backup est open source et totalement gratuit. Il n'y a donc pas de coût logiciel.

Pour le coût du matériel, il est de environ 3500 CHF au total.
- 3500 CHF pour le serveur Dell 
	- Source : https://www.dell.com/fr-fr/shop/cty/pdp/spd/poweredge-r740/per7403r
Pour les disques, en estimant que 4To serait la taille disponible idéale selon notre plan qui arrive a 3700 Go, on prendrait 5 disques de 960 Go Read Intensive à 560,59 CHF.
- 560,59x5 = 2 802,95 CHF pour les disques
	- Source : Sur la même page que le serveur dans les options de configuration, image en dessous

![](assets/Pasted%20image%2020240314111454.png)
## L'utilisation d'un cloud partielle, total ou pas du tout

Dans la version installé lors du projet, aucun cloud n'est utilisé ou mentionné dans la documentation officielle du produit.
## Conclusion

UrBackup est un logiciel de sauvegarde qui présente à la fois des points forts et des points faibles. Mon expérience personnelle avec ce logiciel m'a permis d'identifier certains de ses aspects positifs ainsi que des défis rencontrés lors de son utilisation.

**Points forts :**

1. **Rapidité :** UrBackup se distingue par sa rapidité d'exécution, tant dans les sauvegardes que les restaurations, les 2 pouvant être faites à chaud, ce qui limite les temps d'arrêt des systèmes.

2. **Intuitivité :** L'interface utilisateur d'UrBackup est conçue de manière intuitive, facilitant ainsi la mise en place, configuration et l'utilisation du logiciel, même pour les utilisateurs moins expérimentés.

**Points faibles :**

1. **Absence de cloud :** Un des inconvénients majeurs d'UrBackup est l'absence de fonctionnalités de stockage dans le cloud intégrées. Cela dit il y a des options dans la configuration pour avoir un serveur de backup distant, ou serveur "internet" comme ils l'appellent dans les options.

2. **Compatibilité avec les machines Linux :** De manière générale le logiciel ce met en place facilement, mais j'ai eu des difficultés lors de l'utilisation avec des machines Linux. L'erreur que j'ai rencontré était une problème avec les "shadowcopy", cela était dû a une option de configuration de l'agent sous Linux.

En conclusion, UrBackup offre une solution de sauvegarde rapide et facile a mettre en place, mais présente également des lacunes, notamment l'absence de fonctionnalités de stockage cloud intégrées et des difficultés rencontrées avec les machines Linux. Malgré ces défis, UrBackup reste une option viable pour les utilisateurs recherchant une solution de sauvegarde locale efficace.

