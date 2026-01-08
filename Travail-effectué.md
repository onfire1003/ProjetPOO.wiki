# Suivi du projet

## Semaine 1
- **Création du MCD et du MLD** — *Dani et Samuel*  
<img width="1919" height="1079" alt="MCD (1)" src="https://github.com/user-attachments/assets/771f2726-2f80-46a0-a0f2-0b6b43059e2b" />
<img width="1714" height="920" alt="MLD" src="https://github.com/user-attachments/assets/063acd43-46de-4791-a836-ffb451cded8e" />

- **Création du GitHub et des premiers fichiers de code** — *Joel*  
- **Recherche sur la POO et les bases de données, ainsi que sur l’utilisation d’un ORM** — *Dylan*

## Semaine 2
- **Création de la maquette sur Figma du schéma physique de l’application** — *Dylan et Joel*
  <img width="1391" height="364" alt="image" src="https://github.com/user-attachments/assets/6189fc8a-ee59-4b73-8b99-24aeeba78a2d" />
- **Création du diagramme de classes UML et modification du MCD et du MLD** — *Dani et Samuel*
- **Modification :** — *Modifications apportées au MCD et MLD:
 
Ajout de Adresse_mail, Pseudonyme et Mot_de_passe dans la table Personnes.
Ajout de Date_emprunte et Date_retour dans la table Emprunt pour suivre les durées et retours de livres.
Ajout de Date_expiration dans la table Carte_bibliotheque.
Changement du type de ID_Livres de INT à VARCHAR pour gérer plusieurs exemplaires distincts (ex: 12345678-01, 12345678-02).
Conversion de tous les champs de type VARCHAR contenant des dates en DATE.
Déplacement de la relation Personnes–Emprunt vers Carte_bibliotheque–Emprunt (les emprunts sont associés à la carte).
Mise à jour des cardinalités :
Relation Emprunt–Livres passée en (1,1) et (0,1), une personne peut emprunter un seul livre, et un livre ne peut être emprunté que par une seule personne à la fois.
Nouvelle relation Livres–Nb_exemplaires en (0,n) et (1,1), un livre peut ne pas être disponible en bibliothèque, ou exister en plusieurs exemplaires.*
<img width="1010" height="524" alt="UML_projet_POO 1" src="https://github.com/user-attachments/assets/3bbb9ac8-2314-4f3c-9899-5ec517937cc0" />
<img width="990" height="522" alt="image (1)" src="https://github.com/user-attachments/assets/209d0576-de9f-484d-9c4c-cf852a236b3b" />
<img width="1005" height="474" alt="image (2)" src="https://github.com/user-attachments/assets/81845eb8-6162-4f67-af1f-4bac1e3ed494" />

## Semaine 3
- **Modification de la maquette figma** — *Dylan et Joel*

Page de log in (au démarrage de l'application)

<img width="760" alt="image" src="https://github.com/user-attachments/assets/3d13021e-868f-4949-8236-862ef5b90a1b" />

Page d'accueil

<img width="756" alt="image" src="https://github.com/user-attachments/assets/295c85de-16b3-4c4b-90f2-4424554fa83f" />

Page quand on recherche un livre en particulier dans la barre de recherche

<img width="757"  alt="image" src="https://github.com/user-attachments/assets/ac60cb36-949d-47a8-9b49-68ce45697ab7" />

Page quand on clique sur le logo utilisateur (ce mets par dessus la page actuel)

<img width="757" height="494" alt="image" src="https://github.com/user-attachments/assets/e5abe925-99ec-423b-ac73-b82f58d94cd2" />

Page quand on clique sur le bouton emprunter (mettre l'ID de la carte de la personne qui veut l'emprunter)

<img width="754" height="490" alt="image" src="https://github.com/user-attachments/assets/ab4630ac-c47d-4773-8ab8-562acb8899f1" />

Après avoir mis l'ID (message de confirmation indiquant que le livre a été emprunté)

<img width="753" height="495" alt="image" src="https://github.com/user-attachments/assets/535a121c-4c9d-4623-aa97-b4da3c1747db" />

Page affichée lorsque l’on clique sur le logo du livre (affiche tous les livres qui sont actuellement empruntés)

<img width="751" height="493" alt="image" src="https://github.com/user-attachments/assets/c595bbf4-74da-4ae8-915f-8f563e3e951f" />


- **Recherche sur les UseCase et les scénarios** — *Dani et Samuel*
<img width="732" height="675" alt="image" src="https://github.com/user-attachments/assets/6a0b05dc-fbba-46c2-a7bb-7d124eeedfb5" />

## Semaine 4
- **Rien n'a été fait pour cause de grève** 

## Semaine 5
- **Recherche sur l'ORM** — *Tout le groupe*  
comment l'installer : 'pip install sqlalchemy'
et comment l'utiliser

- **Correction du MCD et MLD** — *Dani*
<img width="1203" height="823" alt="Capture d’écran 2025-12-03 155719" src="https://github.com/user-attachments/assets/75f1e5c9-7fde-4341-9c95-ba46916870b6" />
<img width="1153" height="802" alt="MLD (2)" src="https://github.com/user-attachments/assets/276ae0f1-fdf1-4c43-bb8f-e43ef2e14069" />

- **Création de Classe** — *Joel*  
Création des premières classe : Person, Book et Library  
https://github.com/onfire1003/ProjetPOO/blob/main/Person.py
https://github.com/onfire1003/ProjetPOO/blob/main/Book.py
https://github.com/onfire1003/ProjetPOO/blob/main/Library.py

- **Création de la DB** — *Dylan*  
début de la création de la DB  
https://github.com/onfire1003/ProjetPOO/blob/main/Bdd_biblio.py

- **Création du frontend** — *Samuel*  
Début de l'interface graphique de l'application   
https://github.com/onfire1003/ProjetPOO/blob/main/frontend.py

## Semaine 6
- **Création et améliorations du code pour les classes** — *Joel*  
https://github.com/onfire1003/ProjetPOO/commit/c40c04874386f6cdf39008dcd9982f32444926ad
https://github.com/onfire1003/ProjetPOO/commit/12e8e47887001b4f772bb2ea4ca4e184b70d6af8  
et la classe library a été supprimé

- **Amélioration de la DB** — *Dylan*  
https://github.com/onfire1003/ProjetPOO/commit/0b0d143022e4e55c23b7e0bc58341d1ddf4f8494

- **Changement du MCD et MLD** — *Dani* 
https://github.com/onfire1003/ProjetPOO/commit/eec7c7b77754032235cd6b8eabfcb08d87b86844

## Semaine 7
- **Continuation de la création de la DB et création des données à insérer** — *Dylan et Joel*  
https://github.com/onfire1003/ProjetPOO/blob/main/seed_livres.py
https://github.com/onfire1003/ProjetPOO/blob/main/seed_clients.py
https://github.com/onfire1003/ProjetPOO/blob/main/seed_biblio.py

- **Début du frontend** — *Dani et Samuel*  
https://github.com/onfire1003/ProjetPOO/tree/main/Frontend

## Semaine 8
- **Lier la DB au frontend** — *Dylan et Joel*
https://github.com/onfire1003/ProjetPOO/tree/main/Frontend

- **Continuation du frontend** — *Dani et Samuel*  
https://github.com/onfire1003/ProjetPOO/tree/main/Frontend