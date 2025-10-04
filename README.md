# Projet Transversal - G14

<p align="center">
  <img src="data/app_co2.png" alt="Aperçu de l'application" width="600"/>
</p>

## Description du projet

Cette application web permet de **calculer des itinéraires multi-modes** (voiture, vélo, marche) en estimant **la durée, la distance et les émissions de CO₂** associées.  
Elle offre une **carte interactive** permettant à l’utilisateur de visualiser les trajets, comparer les modes de transport et gérer ses favoris via un espace de connexion.

L’objectif du projet est de proposer un outil de **sensibilisation à l’impact carbone des déplacements** à travers une interface simple et intuitive.

## Wiki

Le wiki est accessible à l'adresse suivante: https://forge.univ-lyon1.fr/mif10_g14_2025/projet-transversal/-/wikis/home

## Dépendances & Compilation

### Frontend

Le frontend est une application React utilisant les dépendances suivantes:

- Leaflet pour la visualisation sous forme de carte
- Tailwind CSS pour les styles
- Vite en tant que bundler
- Apollo Client pour la gestion des requêtes GraphQL

L'ensemble des dépendances est spécifié dans le fichier `frontend/package.json`.

La compilation s’effectue avec npm:

```
cd frontend
npm install
npm run build
```

On obtient un dossier `frontend/dist/` contenant les fichiers qui seront servi par le serveur web.

### Backend

Le backend est écrit en Java Spring Boot. Il utilise principalement les dépendances suivantes :

- Spring GraphQL pour la gestion des requêtes GraphQL
- GraphHopper en tant que moteur de routage géographique
- Hibernate pour la persistance des entités Spring
- Lombok pour simplifier le code

L'ensemble des dépendances est spécifié dans le fichier `pom.xml`.

Le backend est accompagné d’une base de données MySQL gérée automatiquement par Hibernate.

La compilation s’effectue avec Maven:

```
mvn clean package
```

On obtient une archive WAR à déployer sur un serveur Tomcat.

## Crédits

- Ait-Belkacem Élisa
- Chouati Linda
- Gifu Ionut
- Josserand Léo
- Raveloson Maherinirina
- Ruiz Charlotte# Application-web-de-calcul-d-itin-raires-et-d-missions-de-CO-
