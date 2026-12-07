# AdventureWorks — Tableau de bord Power BI

**24,9 M$ de revenus et 10,5 M$ de profit sur 25 200 commandes (janv. 2020 – juin 2022), avec un taux de retour de seulement 2,2 % — un rapport Power BI interactif en 4 pages, construit de bout en bout à partir de 9 fichiers CSV bruts.**

![Tableau de bord AdventureWorks](images/dashboard.png)

## La question d'affaires

AdventureWorks Cycles, fabricant mondial d'équipement de cyclisme, disposait de ses ventes, retours, produits, clients et territoires dans 9 fichiers CSV séparés. La direction n'avait aucune vue unique pour suivre les indicateurs clés (revenus, profit, commandes, retours), comparer les régions, analyser les produits et identifier les clients à forte valeur.

**Objectif :** transformer ces fichiers bruts en un rapport Power BI professionnel qui répond à ces quatre besoins.

## Ce que j'ai construit

### Préparation des données — Power Query
- Connexion et nettoyage des 9 fichiers CSV (typage, valeurs manquantes, formats)
- Fusion des 3 années de ventes et construction d'une table calendrier

### Modèle de données
- Schéma en flocon (snowflake) : tables de faits **ventes** et **retours**, reliées aux dimensions produit, catégorie, client, territoire et date
- Relations et cardinalités vérifiées pour des filtres croisés exacts

### Mesures DAX
- Table de mesures dédiée : **revenus, profit, marge, commandes, quantité, taux de retour**
- Intelligence temporelle : mois précédent, cumul annuel (YTD), comparaisons mensuelles
- Mesures d'objectifs pour le suivi produit (commandes, revenus, profit vs cibles mensuelles)
- Paramètres de champs et paramètre numérique (what-if sur les prix) pour changer de métrique à la volée

### Le rapport — 4 pages, 4 publics
1. **Executive Dashboard** — KPI en cartes, tendance des revenus, commandes par catégorie, top 10 produits avec taux de retour, comparaisons mensuel sur mensuel
2. **Map** — revenus par pays, filtrable par continent
3. **Product Detail** — performance par produit contre les cibles mensuelles, tendance du profit, accès par drill-through
4. **Customer Detail** — 10 500 clients, revenu par client, top 100 clients par revenu, segmentation

### Interactivité (le cœur du projet)
- **Signets (bookmarks)** et boutons de navigation entre les vues
- **Drill-through** vers le détail produit et client
- **Info-bulles personnalisées** (pages tooltips) au survol des graphiques
- Panneau de filtres personnalisé, segments (slicers) et interactions entre visuels ajustées visuel par visuel

## Résultats clés (visibles sur la page Executive ci-dessus)
- Revenus **×3,1** entre le 1er semestre 2021 (3,0 M$) et le 1er semestre 2022 (9,2 M$) — la tendance hebdomadaire monte sans interruption de la mi-2021 à juin 2022
- Marge bénéficiaire de **42 %** sur la période (10,5 M$ de profit pour 24,9 M$ de revenus)
- Commandes par catégorie : **Accessories 17,0 K**, **Bikes 13,9 K**, **Clothing 7,0 K**
- Produit le plus commandé : la bouteille *Water Bottle – 30 oz.* (3 983 commandes) ; le type de produit le plus commandé est *Tires and Tubes*
- Taux de retour global de **2,2 %** seulement — mais les casques *Sport-100* dépassent 3,3 % de retours, et les **shorts** sont le type de produit le plus retourné : deux points de vigilance qualité
- Dernier mois affiché : revenus mensuels de **1,83 M$** (+3,31 % vs mois précédent), 2 146 commandes, 166 retours

## Outils et compétences
Power BI Desktop · Power Query · DAX · Modélisation relationnelle (schéma en flocon) · Signets et navigation · Drill-through · Info-bulles personnalisées · Paramètres de champs et what-if

## Source des données et du projet
Jeu de données AdventureWorks fourni par Microsoft, projet réalisé dans le cadre du cours **« Microsoft Power BI Desktop for Business Intelligence » de Maven Analytics** (connexion et transformation des données, modèle relationnel, mesures DAX, design de tableaux de bord interactifs).

---
*Projet de portfolio — Komi David ABOTSITSE, analyste de données (Gatineau, Québec). Voir aussi : [mon site portfolio](https://sarkvido.github.io/portfolio-analyste-approvisionnement/)*
