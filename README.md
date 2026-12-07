# AdventureWorks — Tableau de bord Power BI

**24,9 M $ de revenus et 10,5 M $ de profit sur 25 200 commandes (janv. 2020 – juin 2022), avec un taux de retour de seulement 2,2 % — un rapport Power BI interactif en 4 pages, construit de bout en bout à partir de 9 fichiers CSV bruts.**

![Tableau de bord AdventureWorks](images/dashboard.png)

**Fichier Power BI téléchargeable :** [AdventureWorks_Report_FINAL.pbix](AdventureWorks_Report_FINAL.pbix) — ouvrez-le dans Power BI Desktop (gratuit) pour explorer le modèle de données, les mesures DAX et les 4 pages interactives du rapport.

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
- Intelligence temporelle : mois précédent, cumul annuel (YTD), comparaisons d'un mois à l'autre
- Mesures d'objectifs pour le suivi produit (commandes, revenus, profit par rapport aux cibles mensuelles)
- Paramètres de champs et paramètre numérique (what-if sur les prix) pour changer de métrique à la volée

### Le rapport — 4 pages, 4 publics
1. **Executive Dashboard** — indicateurs en cartes, tendance des revenus, commandes par catégorie, top 10 des produits avec taux de retour, comparaisons mensuelles
2. **Map** — revenus par pays, filtrables par continent
3. **Product Detail** — performance de chaque produit par rapport à ses cibles mensuelles, tendance du profit, accès par drill-through
4. **Customer Detail** — 17 400 clients uniques, 1 431 $ de revenu moyen par client, top 100 des clients par revenu (615 329 $), segmentation par niveau de revenu et par profession

## Aperçu des pages

### Page Map — où AdventureWorks vend-t-elle ses 25 164 commandes ?

![Page Map du rapport AdventureWorks](images/map.png)

Six marchés seulement, répartis sur trois continents :

| Continent | Commandes | Part | Détail par pays |
|---|---|---|---|
| Amérique du Nord | 11 724 | 46,6 % | États-Unis 8 700 · Canada 3 024 |
| Europe | 7 380 | 29,3 % | Royaume-Uni 2 771 · France 2 315 · Allemagne 2 294 |
| Pacifique | 6 060 | 24,1 % | Australie 6 060 (deuxième marché du groupe) |
| **Total** | **25 164** | **100 %** | |

Près d'une commande sur deux vient d'Amérique du Nord, et l'Australie, à elle seule, est le deuxième marché du groupe. Aucune présence en Asie, en Amérique du Sud ou en Afrique : la carte pose la question de l'expansion géographique. Les boutons en haut — **Select all / Europe / North America / Pacific** — sont des **signets (bookmarks)** qui filtrent la vue par continent en un clic.

*Totaux recalculés depuis les fichiers sources du projet, vérifiés dans le rapport et réconciliés avec le total : 25 164 commandes (25,2 K affichées dans Power BI).*

### Page Product Detail — chaque produit par rapport à ses cibles

![Page Product Detail du rapport AdventureWorks](images/product-detail.png)

Ici, le produit le plus vendu, la bouteille *Water Bottle – 30 oz.* : **404 commandes** dans le mois, contre une cible de 438 ; **4 067 $ de revenus** (cible : 4 292 $) et **2 546 $ de profit** (cible : 2 687 $) — légèrement sous les trois cibles, ce que les jauges montrent immédiatement.

Le curseur **Price Adjustment (+10 %)** recalcule le profit ajusté en direct (courbe turquoise) : c'est un paramètre what-if en DAX. Le sélecteur de métrique (Orders / Revenue / Profit / Returns) est un paramètre de champ.

### Page Customer Detail — qui sont les clients qui comptent ?

![Page Customer Detail du rapport AdventureWorks](images/customer-detail.png)

**17 400 clients uniques** et un revenu moyen de **1 431 $ par client**. Le top 100 des clients cumule à lui seul 1 272 commandes et **615 329 $** de revenus ; le premier client, **Maurice Shan**, pèse 12 408 $ en 6 commandes.

Les commandes viennent surtout des revenus moyens (11,6 K) et faibles (10,3 K) — les hauts revenus ne pèsent que 2,8 K — et des professions qualifiées (*Professional* : 7,9 K ; *Skilled Manual* : 6,0 K). Un bouton bascule entre *Total Customers* et *Revenue per Customer*.

### Interactivité (le cœur du projet)
- **Signets (bookmarks)** et boutons de navigation entre les vues
- **Drill-through** vers le détail produit et le détail client
- **Info-bulles personnalisées** (pages tooltips) au survol des graphiques
- Panneau de filtres personnalisé, segments (slicers) et interactions entre visuels ajustées visuel par visuel

## Résultats clés (visibles sur la page Executive ci-dessus)
- Revenus **×3,1** en un an :
  - Premier semestre 2021 : 3,0 M $
  - Premier semestre 2022 : 9,2 M $
  - La tendance hebdomadaire monte sans interruption de la mi-2021 à juin 2022
- Marge bénéficiaire de **42 %** sur la période (10,5 M $ de profit pour 24,9 M $ de revenus)
- Commandes par catégorie : **Accessories 17,0 K**, **Bikes 13,9 K**, **Clothing 7,0 K**
- Produit le plus commandé : la bouteille *Water Bottle – 30 oz.* (3 983 commandes) ; le type de produit le plus commandé est *Tires and Tubes*
- Taux de retour global de **2,2 %** seulement — mais les casques *Sport-100* dépassent 3,3 % de retours, et les **shorts** sont le type de produit le plus retourné : deux points de vigilance qualité
- Dernier mois affiché : revenus mensuels de **1,83 M $** (+3,31 % par rapport au mois précédent), 2 146 commandes, 166 retours

## Outils et compétences
Power BI Desktop · Power Query · DAX · Modélisation relationnelle (schéma en flocon) · Signets et navigation · Drill-through · Info-bulles personnalisées · Paramètres de champs et what-if

## Source des données et du projet
Jeu de données AdventureWorks fourni par Microsoft ; projet réalisé dans le cadre du cours **« Microsoft Power BI Desktop for Business Intelligence » de Maven Analytics** (connexion et transformation des données, modèle relationnel, mesures DAX, conception de tableaux de bord interactifs).

---
*Projet de portfolio — Komi David ABOTSITSE, analyste de données (Gatineau, Québec). Voir aussi : [mon site portfolio](https://sarkvido.github.io/portfolio-analyste-approvisionnement/)*
