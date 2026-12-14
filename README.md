# Analyse des ventes — Power BI

Projet d'analyse des ventes réalisé sous **Power BI**, incluant le jeu de données brut, le fichier interactif du tableau de bord.

## Objectifs du projet
- Nettoyer et structurer les données de ventes brutes.
- Suivre les indicateurs clés de performance (KPI) commerciaux et l'évolution des ventes.
- Rendre les résultats accessibles aussi bien via Power BI Desktop que sous forme de rapport statique.

## Structure du dépôt
- `projet.pbix` : modèle de données, mesures et tableau de bord interactif Power BI.
- `sale_dirty_dataset.csv` : jeu de données source brut utilisé pour le nettoyage et l'analyse.
- `README.md` : présentation du projet et guide d'utilisation.

## Démarche et nettoyage des données
- Inspection des anomalies et incohérences dans `sale_dirty_dataset.csv` (valeurs manquantes, formats, doublons ou catégories à uniformiser — à ajuster selon votre travail).
- Préparation des tables et création des calculs/visuels dans Power BI.
- Vérification de la mise en page et exportation du rapport en PDF.

## Comment consulter le projet
1. Téléchargez le dépôt (**Code** > **Download ZIP**) ou clonez-le avec Git.
2. Ouvrez `projet.pbix` avec **Power BI Desktop** pour explorer les filtres et les visualisations *(pensez à mettre à jour la source de données vers votre `sale_dirty_dataset.csv` local si Power BI vous le demande)*.

