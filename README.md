---
title: "1.1 DAX - Introduction à DAX"
description: "Révise le schéma en étoile et les contextes d'évaluation, puis crée ta première mesure DAX dans Power BI."
show_toc: true
---

## Introduction

DAX (Data Analysis Expressions) est un langage de formule développé par Microsoft pour la manipulation et l'analyse de données dans Power BI.  
Dans cette ressource, nous rappellerons les notions clés pour débuter avec DAX.  
Tu seras ensuite amené à importer différents fichiers Excel, à réaliser la modélisation en schéma en étoile et à créer ta première formule DAX.

## Objectifs

- ✅ Maîtriser les concepts de modélisation avec DAX
- ✅ Mettre en pratique le schéma en étoile
- ✅ Comprendre et appliquer les contextes d'évaluation

## Connaissances théoriques

### Rappel DAX et modélisation des données

Pour utiliser DAX efficacement, il est important de maîtriser la modélisation des données. Le schéma recommandé dans Power BI est le schéma en étoile, structuré sur une table de faits entourée de tables de dimensions.

Voici un exemple de **schéma en étoile** pour analyser les ventes d'une entreprise :

![](images/power-bi-star-schema.png)

- **"Sales"** est la table de faits, contenant des données numériques à analyser (Coût, Revenu, Quantité).
- Les **tables de dimensions** (Date, Produit, Client, Magasin) fournissent des détails descriptifs sur les données de la table de faits, permettant des analyses selon différents axes.

Chaque **table de dimension** est liée à la **table de faits** par une relation **one-to-many**. La flèche indique le **sens de la relation**, de la dimension vers la table de faits. Par exemple, la dimension Produit est liée à la table Sales via :

- La clé primaire `ProductID` de la table **Produit**.
- La clé étrangère `ProductID` de la table **Sales**.

Le **sens de la relation** est de **produit** vers **sales**.  
Cela signifie que la table Produit peut filtrer les mesures dans la table Sales, par exemple, pour calculer le total des revenus par catégorie de produit.

**Bonnes pratiques de modélisation :**

1. **Utiliser le Schéma en Étoile** avec des relations One (table de dimension) - Many (table de faits).
2. **Privilégier les Relations Unidirectionnelles** de la table de dimension vers la table de faits.
3. **Inclure uniquement les Données Nécessaires** pour éviter la surcharge d'informations.

### Contexte d'Évaluation en DAX

En DAX, il est important de comprendre deux types de contextes : le **Contexte de Filtre** et le **Contexte de Ligne**.

1. **Contexte de Filtre** :
   - **Qu'est-ce que c'est ?** C'est ce qui détermine quelles données sont prises en compte pour un calcul.
   - **Exemple** : si tu as une mesure DAX indiquant le total des ventes, en rajoutant un filtre catégorie de produit, la mesure s'ajustera en fonction de la catégorie de produit sélectionnée.

2. **Contexte de Ligne** :
   - **Qu'est-ce que c'est ?** C'est ce qui détermine comment DAX calcule des valeurs pour chaque ligne individuelle d'une table.
   - **Exemple** : si tu as une table de ventes avec "Coût Unitaire" et "Nombre de Produits Commandés", pour calculer le "Prix Total par Produit", DAX multiplie ces deux valeurs pour chaque ligne. Chaque ligne est calculée séparément, donnant un résultat spécifique pour chaque produit vendu.

Ces deux contextes aident à comprendre comment DAX effectue les calculs et ajuste les résultats en fonction des filtres et des données spécifiques de chaque ligne.

## Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce qu'une table de faits dans un schéma en étoile ?", "options": ["Une table contenant des données descriptives.", "Une table contenant des mesures numériques que nous souhaitons analyser.", "Une table contenant des dates et des produits."], "correct": 1}, {"question": "Quel est le rôle des tables de dimensions dans un schéma en étoile ?", "options": ["Elles contiennent des données numériques.", "Elles fournissent des informations descriptives sur les données de la table de faits.", "Elles stockent les résultats des calculs."], "correct": 1}, {"question": "Dans un schéma en étoile, quelle est la direction de la relation entre une table de dimension et une table de faits ?", "options": ["De la table de faits vers la table de dimension.", "De la table de dimension vers la table de faits.", "Bidirectionnelle."], "correct": 1}, {"question": "Comment le schéma en étoile facilite-t-il l'analyse des données en DAX ?", "options": ["Il crée des calculs plus complexes.", "Il simplifie la structure des données avec une table centrale de faits et des tables de dimensions claires.", "Il ajoute des données supplémentaires dans les tables."], "correct": 1}, {"question": "Que fait le Contexte de Filtre ?", "options": ["Il calcule des valeurs pour chaque ligne de la table.", "Il détermine quelles données sont prises en compte pour les calculs en fonction des filtres appliqués.", "Il crée des nouvelles tables."], "correct": 1}, {"question": "Quel exemple identifie un Contexte de Filtre ?", "options": ["Multiplier le \"Coût Unitaire\" par le \"Nombre de Produits Commandés\".", "Filtrer une table de ventes pour afficher uniquement les ventes d'une année spécifique.", "Calculer le total des ventes pour chaque produit."], "correct": 1}, {"question": "Que fait le Contexte de Ligne ?", "options": ["Il ajuste les résultats en fonction des filtres appliqués dans une visualisation.", "Il calcule des valeurs spécifiques pour chaque ligne d'une table.", "Il détermine les relations entre les tables de faits et de dimensions."], "correct": 1}, {"question": "Quel exemple identifie un Contexte de Ligne ?", "options": ["Afficher les ventes d'une région particulière.", "Calculer la remise totale appliquée à chaque produit en fonction du pourcentage de remise et du nombre d'unités vendues pour chaque ligne.", "Appliquer un filtre pour une année spécifique."], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Challenge

Nous allons utiliser la base de données **Microsoft Adventureworks**, composée de fichiers CSV pour différentes entités commerciales comme les clients, les produits, les employés, et les commandes.

Les objectifs de ce challenge sont :

1. **Importer les données**
2. **Nettoyer les données**
3. **Établir le modèle de données**
4. **Créer ta première mesure DAX et comprendre le changement de contexte**

````stepper
# Étape 1

- Télécharger les données [Microsoft Adventureworks](https://github.com/microsoft/powerbi-desktop-samples/raw/refs/heads/main/AdventureWorks%20Sales%20Sample/AdventureWorks%20Sales.xlsx)
- Importer les tables suivantes : Customer, Date, Product, Reseller, Sales, Sales Order, Sales Territory

# Étape 2

- Dans Power Query, vérifier que les types des données sont équivalents au référentiel ci-dessous

![](images/powerbi-datatype.png)

# Étape 3

Vérifier que ton modèle de données ressemble à l'image suivante

![](images/data-model-1.png)

# Étape 4

- Finaliser tous les liens entre les tables Date et Sales

![](images/data-model-suite.png)

- Vérifier que le modèle de données ressemble au schéma suivant

![](images/data-model-final.png)

# Étape 5

- Créer une table vide nommée Mesures, dans laquelle on va rajouter toutes les mesures créées. Ceci permet d'avoir un travail propre et organisé.
- Introduire cette première mesure qui permet de calculer le total des ventes :

```dax
total_vente = SUM(Sales[Sales Amount])
```

# Étape 6

L'objectif est d'observer la mesure `total_vente` dans différents contextes.

- Mettre la mesure dans une carte
- Observer la mesure dans un contexte différent : rajouter un segment (filtre) catégorie de produit et vérifier que la mesure change en fonction de la sélection. Ici, on applique un contexte de filtre.
- Rajouter un segment mois et année. Créer une table contenant le `total_vente` par catégorie de produit. Vérifier que les valeurs changent en fonction de la sélection.
- Rajouter une nouvelle colonne calculée dans la table Product qui calcule la différence entre les colonnes "List Price" et "Standard Cost". Ici, on applique un contexte de ligne.
````

### Critères de réussite

- Ton **modèle final** de données coïncide avec le résultat attendu
- Les visuels demandés dans l'étape 6 sont réalisés

---

[Voir la solution](solution){:.alert-info}
