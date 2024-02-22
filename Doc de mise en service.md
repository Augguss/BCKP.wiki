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
    - La structure du test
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
    - Présentation de la solution (logiciel)
    - Une analyse de la situation  
        - Politique de Backup, planification des backups  
        - Taille mémoire
    - Une justification du matériel  
    - Implémentation (uniquement POC)  
    - Coût
    - L'utilisation d'un cloud partielle, total ou pas du tout
    - Conclusion

# Rapport de mise en service - DGS
## Présentation de la solution (logiciel)

### Ur Backup
[Source logiciel](https://www.urbackup.org/)





## Une analyse de la situation

Lorem Ipsum

### Politique de Backup, planification des backups

![](20240201_093910.jpg)
### Plan de backup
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

Choisir SRV Physique ?

## Implémentation (uniquement POC)

- Vous devrez présenter au professeur un POC (1/3)
    - La structure du test
    - Un test de sauvegarde et de restauration de au minimum :
        - un poste nomade  
            - Si le système le permet la sauvegarde doit être faite à chaud
        - un répertoire du serveur de fichier
        - Le serveur web
## Coût

## L'utilisation d'un cloud partielle, total ou pas du tout

## Conclusion

