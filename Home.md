POO + DB
utiliser ORM


Ordre générale des étapes du projet.
Interface en Tkinter -> Surcouche / Services-> Accès à la base donnée -> base de données.
Le rôle du POO (Programmation Orientée Objet)
Ça va nous permettre de modéliser l’application sous formes d’objets.
Un livre est un objet avec des attributs : titre, auteur, nombres d’exemplaires etc…
Une personne à comme objet : nom, prénom, un mail, un identifiant
Un emprunt représente l’action d’une personne qui prend un livre avec une date de début et de fin
Ces objets ne connaissent rien de la base de données, ils seront là pour représenter les données logiques de l’application
La couche base de données (DB)
Cette couche s’occupe uniquement d’interagir avec la base de données
Son rôle étant de :
 
D’enregistrer les objets (livres, membres, emprunts…)
De lire les données depuis la base
De modifier ou supprimer des enregistrements
C’est cette partie du projet, qui s’occupe des requêtes SQL et de la connexion.
 

La surcouche (Service métier)
 
C’est le cerveau de l’application
Elle contient les règles, c’est la logique de ce qui est permis de faire ou non
Exemple :
Quand un membre emprunte un livre.
Il faut vérifier que le livres existe
Vérifier qu’un exemplaire soit disponible
Enregistrer l’emprunt
Enlever l’exemplaire emprunter de la DB
Quand un livre est rendu.
Rajouter l’exemplaire qui a été emprunter dans la DB
La surcouche utilise la base de données pour faire les opérations.
Mais elle décide dans quel ordre et ses conditions. 
         
     
L’interface Tkinter
L’interface sert à afficher les données des actions de l’utilisateur.
Quand un utilisateur va cliquer sur ‘’emprunter’’ le système va se mettre à jour dans le backend.
Elle va simplement appeler une méthode de la surcouche : comme : livre_id,  personne_id…)
 

Comment ça communique ensemble
Si l’utilisateur clique sur ‘’Emprunter’’ dans Tkinter.
Tkinter va appeler la méthode service.emprunter(livre_id, membre,id) qui est situé dans le backend.
La surcouche va vérifier les conditions
Est-ce qu’il existe ?
Est-ce qu’il est disponible ?
Est-ce que la personne existe ?
Si tout va bien et qu’aucune erreur est présente :
Elle demande à la couche DB d’insérer un nouvel enregistrement dans la table emprunts
Elle va demander aussi de mettre à jour la quantité du livres qui a été emprunter
La surcouche va renvoyer le résultat à Tkinter, qui affiche le message ‘’Emprunt enregistré’’ et ça se nomme le flux logique ou use case. 