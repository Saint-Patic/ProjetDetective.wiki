# _**Cahier des charges - Scott Détective**_
## _Fait par Alexis Demarcq, Nathan Lemaire et Quentin Henrard_
## 1. Présentation du client
M. Scott est un détective, enquêteur dans la ville de Cyberville. Son travail consiste à traquer les criminels,
rassembler les preuves et démêler les mystères.
## 2. Présentation du projet
M. Scott rencontre des difficultés croissantes à gérer les enquêtes de Cyberville sans système informatique centralisé. Une enquête peut inclure plusieurs suspects, preuves, témoignages et dossiers annexes. Il souhaite une solution numérique pour remplacer le support papier et simplifier la gestion des enquêtes.
## 3. Objectif du client
Son besoin est un système de rangement et de suivi des enquêtes sous la forme d’une grande armoire sécurisée
où il pourra :

• Organiser et classer ses enquêtes.

• Stocker les preuves.

• Surveiller et gérer les suspects.

Le système doit être robuste et offrir une sécurité élevée pour protéger les données sensibles.
## 4. Intervenants

• Client : M. Scott, détective.

• Prestataires : Nathan LEMAIRE, Alexis DEMARCQ, Quentin HENRARD.

• Coach EPHEC-TI : Mme Van den Schrieck et Mr Dubruille.
## 5. Cible / Utilisateurs
Ce système sera utilisé par :

• Les enquêteurs du commissariat.

• Les superviseurs.

• Les experts scientifiques, indépendamment de leur grade.

## 6. Demandes fonctionnelles
### 6.0.1. Fonctionnalités principales :

- Centraliser les enquêtes, preuves et suspects dans une base de données unique.

- Organiser les enquêtes selon des critères spécifiques (dates, types de crimes, responsables).

- Offrir un système de recherche performant permettant de retrouver rapidement des informations précises.

### 6.0.2. Sécurité :

- L’application doit être sécurisée pour éviter les fuites de données sensibles. Elle sera disponible en local sur les ordinateurs

- L’application doit être une application sur ordinateur

- L’application doit inclure une gestion de grades et de permissions pour chaque employé

- L'application se fera sans utilisation d’internet
### 6.0.3. Interface et customisations :

- L’interface doit être simple d'utilisation s

- L’urgence des enquêtes doit pouvoir être gérée en fonction de leur date d’ouverture et du type de crime grâce à
un code couleur
### 6.0.4. Longévité et évolutivité :

- Génération de rapports rapide sur les enquêtes

- Sauvegarde automatique des données

- générer et gérer des logs pour chaque modification de chaque enquêtes


### 6.0.5. Reformulation SMART des demandes fonctionnelles :
- Trier les enquêtes par type de crime, date d’ouverture et responsable principal.
- Implémenter un système de recherche permettant de retrouver une enquête ou une preuve en moins de 5 secondes.
- Générer automatiquement un rapport à la clôture d’une enquête, incluant toutes les preuves et conclusions associées.
- Limiter l’accès aux dossiers sensibles en fonction des grades des utilisateurs.
## 7. Contraintes
L’application doit se passer d’internet pour des raisons de sécurité de données. Elle doit aussi être accessible par
toute l'équipe en charge de cette dernière en même temps ainsi que par les cadres afin de permettre des présentations d’avancement sur les
enquêtes. L’application doit être évolutive et instinctive pour garantir sa longévité et sa bonne prise en main. Une
documentation complète doit être fournie et intégrée à l’application.
## 8. Charte graphique / ergonomie
M. Scott voudrait une application simple et instinctive où plusieurs fenêtres peuvent être ouvertes en même temps.
L’apparence de l’application doit être sobre sans trop de fioritures. Elle doit pouvoir s’adapter au différentes tailles
d’appareils.
Les différentes fonctionnalités de l’application doivent être: l’accès aux affaires en cours, aux suspects et aux preuves.
Chaque affaire doit pouvoir avoir différents champs indiquant son type d’enquête.
Finalement, en clôturant une enquête, il doit être possible de générer automatiquement le rapport de celle-ci.
## 9. Enveloppe budgétaire
Un accord de 80.000€ de budget a été décidé entre le client et le développeur. Cette somme couvrira le développe-
ment, l’infrastructure et la maintenance de l’application.
Le projet sera suivi au fur et à mesure de son avancement afin de créer une application la plus fidèle à la demande
du client.
2
## 10. Planification
La deadline du projet est pour la S14, c’est à dire la semaine du 16 décembre 2024. Une réunion sera planifiée pour
toutes les 2 semaines le mardi à 13h45. Lors de ces réunions, des test seront effectués afin de vérifier l’avancement du
projet ainsi que des ajustements de ce dernier.
## 11. Prototype / MVP
Le premier prototype (MVP) sera une application en ligne de commande permettant :
1. Ajout d’enquêtes : Possibilité de créer des enquêtes avec des champs tels que nom, date d’ouverture, priorité et type de crime.
1. Ajout d’éléments à une enquête : Ajout de suspects, preuves et témoignages à une enquête existante.
1. Recherche : Rechercher une enquête précise via un prompt par nom, date ou priorité.
1. Visualisation : Affichage des détails complets d’une enquête, incluant tous les éléments liés (suspects, preuves, témoignages).
1. Exportation : Génération d’un rapport texte pour une enquête précise.

Ce MVP sera exécuté via l’invite de commande et permettra de tester les principales fonctionnalités avant de développer une interface graphique.

## Liens vers les différentes conversations avec le chatbot:

Alexis : https://chatgpt.com/share/670e5e4b-8e24-8003-8ece-1f6f5050e8f2

Nathan : https://chatgpt.com/share/6713bf16-cbb4-8009-a3ae-9aa59922c640

Quentin : https://chatgpt.com/share/670e5e40-b268-8011-8afd-e8795bf6ca7b