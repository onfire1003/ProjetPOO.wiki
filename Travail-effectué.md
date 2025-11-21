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

- **Recherche sur les UseCase et les scénarios** — *Dani et Samuel*
<img width="732" height="675" alt="image" src="https://github.com/user-attachments/assets/6a0b05dc-fbba-46c2-a7bb-7d124eeedfb5" />