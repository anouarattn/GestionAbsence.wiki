Welcome to the GestionAbsence wiki!

# Conception
## Diagramme des classes 
### Version 0.1

![](https://github.com/anouarattn/GestionAbsenceDocs/blob/master/projetDesign/diagrammeClasses0.1.PNG)

### Version 0.2

- Amélioration de la version 0.1 : Crée une classe entière(Niveau_Filiere) et par conséquent une entité dans la base n'est pas optimal,  les instances possibles de Niveau_Filere sont connus!!!!

![](https://github.com/anouarattn/GestionAbsenceDocs/blob/master/projetDesign/diagrammeClasses0.2.PNG)

## Cycle de vie d'une classe de formation

Une classe de formation passe durant ses années d'études par un X nombre d'états, X sera égale au nombre d'années d'études pour la filière à laquelle appartient la classe

_Par Exemple : une classe d'une filière d'ingénieur va passer par 3 états, chaque état correspond a une année universitaire_, a la fin l'état diplômé est attribué a la classe.

Le nombre X dépend de la classe Type_Filiere

### Diagramme d'état transition de la classe _Classe_
![](https://github.com/anouarattn/GestionAbsenceDocs/blob/master/projetDesign/etatTransitionClasse0.1.PNG)


