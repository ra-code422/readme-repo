# Exercice N°1
## First Repo & Simple Commit
L'ensemble des instructions suivantes doivent ètre réalisés exclusivement via le terminal, sauf la dernière.

__Objectifs :__ Comprendre comment créer un repo,y effectuer des changements, et suivre l'historique.

* Créez un nouveau repo GitHub appelé __git-learning-1.__
* Clonez le localement
* Créez un fichier README.md with some text (exemple: "Mon premier projet Git")
* Ajoutez une autre ligne au README.md (votre nom et le numéro de votre MAc), puis faites un commit, puis un push final
* Sur GitHub, vérifier l'historique des commits

# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* echo "Mon premier projet Git" > README.md : permet d'Ecrire  un texte et le rediriger dans le ficher README.md crée grace à la commande >
* echo "nom et numéro de Mac" >> README.md : permet de faire un ajout de texte grace à la commende >>
* git add README.md : permet de déplace des modifications du répertoire de travail (votre dossier de travail) vers la zone de staging (ou index), qui est une zone d'attente avant le prochain commit.
* git commit -m "description" : permet d'enregistrer des modifications stagées (ajoutées avec git add) dans un dépôt Git, créant ainsi une "version" stable du projet avec un message descriptif. 
* git push -u origin main: permet de transfère les commits (changements enregistrés localement) d'un dépôt local vers un dépôt distant.
![capture](/image/exercice1.png)
# Exercice N°2
## Branching & Merging
L'ensemble des instructions suivantes doivent ètre réalisés exclusivement via le terminal, sauf la dernière.

Notez que vous devrez surement installez Github CLI pour cet exercice.

__Objectifs :__ Apprendre à créer des branches, y effectuer des changements et les merger dans la branche main

* Depuis un repo clonez du nom: git-learning-2 que vous aurez créez créez une nouvelle branche du nom de myself.
* Créez un fichier about.txt avec des infos sur vous (nom, prénom, lieu de naissance...)
* Faites un commit puis, puis pushez la branche myself.
* Faites un pull request de git-learning-2/myself -> main.
* Mergez le pull request.
* Sur GitHub, vérifier l'historique.

# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* touch about.txt : permet de crée le fichier about.txt
* git checkout -b myself: permet de créer et basculer directement vers la nouvelle branche myself
* echo "nom, prénom, lieu de naissance.." > about.txt : permet d'Ecrire  un texte et le rediriger dans le ficher about.txt  crée grace à la commande >
* git add about.txt: permet de déplace des modifications du répertoire de travail (votre dossier de travail) vers la zone de staging (ou index), qui est une zone d'attente avant le prochain commit.
* git commit -m "description" : permet d'enregistrer des modifications stagées (ajoutées avec git add) dans un dépôt Git, créant ainsi une "version" stable du projet avec un message descriptif. 
* git push -u origin main: permet de transfère les commits (changements enregistrés localement) d'un dépôt local vers un dépôt distant.
* gh pr create : permet de faire une demande de  tirage c'est a dire demande pour que les changements soient fusionnés
* gh pr merge <pr numero> : permet de fusionner la pull request
![capture](/image/exercice2.png)
![capture](/image/exercice2suite.png)

# Exercice N°3
## Gestion des conflits durant le merging
L'ensemble des instructions suivantes doivent ètre réalisés exclusivement via le terminal.

__Objectifs :__ Comprendre comment créer un repo,y effectuer des changements, et suivre l'historique.

* Créez un nouveau repo GitHub appelé git-learning-3.
* Sur la branche main, ajoutez un nouveau fichier notes.txt avec pour contenu "Ligne écrite depuis la branche main".
* Faites un commit et pushez.
* Créez une branche conflict-test
* Editez note.txt depuis la branche conflict-test et insérez y la phrase "Ligne écrite depuis la branche conflict-test".
* Faites un commit et pushez.
* Revenez à la branche main et remodifiez notes.txt différemment avec la phrase "Ligne écrite depuis la branche main pour la seconde fois".
* Faites un commit et pushez.
* Essayez de merger la branche conflict-test dans main.
* Vous obtiendrez une erreur.

* Ouvrez notes.txt depuis votre éditeur de code, et résolvez le conflit manuellement (décidez de gardez les deux lignes).
* Vérifiez la version finale sur Github en ouvrant note.txt.

# Solution
## liste des commandes utilisés
* gh repo create: Elle permet de crée un repo
* git clone <repository_url> : Elle permet Clonez localement
* touch notes.txt : permet de crée le fichier notes.txt
* git checkout -b conflict-test: permet de créer et basculer directement vers la nouvelle branche myself
* echo "Ligne écrite depuis la branche conflict-test" > notes.txt : permet d'Ecrire  un texte et le rediriger dans le ficher notes.txt  crée grace à la commande >
* git add notes.txt: permet de déplace des modifications du répertoire de travail (votre dossier de travail) vers la zone de staging (ou index), qui est une zone d'attente avant le prochain commit.
* git commit -m "description" : permet d'enregistrer des modifications stagées (ajoutées avec git add) dans un dépôt Git, créant ainsi une "version" stable du projet avec un message descriptif. 
* git push -u origin main: permet de transfère les commits (changements enregistrés localement) d'un dépôt local vers un dépôt distant.
* git checkout main: permet de basuler sur la branche main
* git merge conflict-test: permet Fusionne la branche conflict-test dans ma branche actuelle (main)
![capture](/image/exercice3.png)
![capture](/image/exercice3suite.png)
![capture](/image/exercice3suit.png)



