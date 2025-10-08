# Exercice N°1
# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* echo "Mon premier projet Git" > README.md : permet d'Ecrire  un texte et le rediriger dans le ficher README.md crée grace au signe >
* echo "nom et numéro de Mac" >> README.md : permet de faire un ajout de texte grace au signe  >>
* git add README.md : permet de déplace des modifications du répertoire de travail 
* git commit -m "description" : permet d'enregistrer des modifications 
* git push -u origin main: permet de transfèrer les commits d'un dépôt local vers un dépôt distant.
![capture](/image/exercice1.png)
# Exercice N°2
# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* touch about.txt : permet de crée le fichier about.txt
* git checkout -b myself: permet de créer et basculer directement vers la nouvelle branche myself
* echo "nom:SOUMAILA HAMIDOU, prénom: Rafiatou, Née:Karma" > about.txt : permet d'Ecrire  un texte et le rediriger dans le ficher about.txt  crée grace au signe  >
* git add about.txt: permet de déplace des modifications du répertoire de travail 
* git commit -m "description" : permet d'enregistrer des modifications 
* git push -u origin main: permet de transfèrer les commits d'un dépôt local vers un dépôt distant.
* gh pr create : permet de faire une  demande pour que les changements soient fusionnés
* gh pr merge <pr numero> : permet de fusionner la pull request
![capture](/image/exercice2.png)
![capture](/image/exercice2suite.png)
# Exercice N°3
# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* touch notes.txt : permet de crée le fichier notes.txt
* git checkout -b conflict-test: permet de créer et basculer directement vers la nouvelle branche myself
* echo "Ligne écrite depuis la branche conflict-test" > notes.txt : permet d'Ecrire  un texte et le rediriger dans le ficher notes.txt  crée grace au signe >
* git add notes.txt: permet de déplace des modifications du répertoire de travail
* git commit -m "description" : permet d'enregistrer des modifications 
* git push -u origin main: permet de transfèrer les commits d'un dépôt local vers un dépôt distant.
* git checkout main: permet de basuler sur la branche main
* git merge conflict-test: permet Fusionne la branche conflict-test dans ma branche actuelle (main)
![capture](/image/exercice3.png)
![capture](/image/exercice3suite.png)
![capture](/image/exercice3suit.png)



