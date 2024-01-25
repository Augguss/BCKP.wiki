### Table des matières

[Situation](https://github.com/Augguss/BCKP/wiki/Cahier-des-charges#situation)

[Consignes](https://github.com/Augguss/BCKP/wiki/Cahier-des-charges#consignes)

## Situation 
Vous êtes mandaté pour mettre en place une politique de backup à l’aide du logiciel choisi dans la liste (travail de groupe) au sein de l'informatique d'une PME et vous proposez le matériel à acquérir pour réaliser ces sauvegardes.

Dans cet environnement réseau, il faudra sauvegarder :

- 30 postes nomades (PC Portable) avec des données dessus (5 Go);
- 1 serveur Web (debian)
- 1 serveur AD (windows serveur)
- 1 serveur de fichier qui contient :
    -  des communs pour les 4 secteurs de l'entreprise (10 go par secteurs) :
        - Direction
        - RH
        - Production
        - Recherche
    -  des répertoires personnelles pour les 100 employés (5go par employés)
## Consignes :

- Vous avez 6 semaines pour faire ce travail (sans compter les vacances scolaires)
- Travail individuel

- Vous devez rendre un rapport avec au minimum (50%):
    - Présentation de la solution (logiciel)
    - Une analyse de la situation et une justification du matériel
        - Politique de Backup
        - Taille mémoire
    - Implémentation (uniquement POC)
    - Coût
    - L'utilisation d'un cloud partielle, total ou pas du tout
    - Conclusion
        
- Vous devrez présenter au professeur un POC (20%)
    - La structure du test
    - Un test de sauvegarde et de restauration de au minimum :
        - un poste nomade  
            - Si le système le permet la sauvegarde doit être faite à chaud
        - un répertoire du serveur de fichier
        - Le serveur web
- Vous aurez une présentation oral (semaine 8) devant la classe (30%)  
    - 10-15min de présentation
    - 10 min de questions
    - Contenu:
        - Présentation de la solution, des points positifs et négatifs
        - Présentation de l'analyse, du matériel et des coûts
        - Retour sur le POC
        - Conclusion
        - La présentation ne contiendra pas de test pratique