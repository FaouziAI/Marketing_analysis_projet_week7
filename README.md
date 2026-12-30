
# Projet 7 — Statistical Analysis of Marketing Campaigns
Les statistiques appliquées au Marketing Analytics.

## 1. Prérequis:

- Python
- Jupyter Notebook
- Python's Library (pandas)

## 2. Compétence professionnelle visée :
être capable d'expliquer pourquoi une campagne performe mieux qu'une autre, en s'appuyant sur des indicateurs statistiques plutôt que sur de simples impressions.

## 3. Objective de l'entreprise: 

Une agence de marketing digital à Casablanca gère trois campagnes Meta Ads pour une boutique marocaine spécialisée dans les accessoires et produits artisanaux.

Après 14 jours, le responsable marketing remarque que les campagnes génèrent des nombres de conversions différents.

Il souhaite savoir :
- Quelle campagne est la plus régulière ?
- Quelle campagne présente les performances les plus variables ?
- Existe-t-il une relation entre les dépenses et les conversions ?
- Peut-on identifier des journées anormalement performantes ou faibles ?

## 4. Dataset

Variable	Signification
day	Jour de campagne
campaign	Nom de la campagne
spend_mad	Dépenses publicitaires
clicks	Nombre de clics
conversions	Nombre de conversions


## 5. Processus d'analyse

Le projet suive ces etapes: 

1. Definir les donnees.
2. Statistique descriptive.
3. Distribution et valeurs aberrantes.
4. Analyse de correlation .
5. Interpretations des donnees.


## 6. Notions statistiques à connaître
A. Mean — Moyenne
La moyenne permet de mesurer la performance moyenne d'une campagne.

B. Median — Médiane
La médiane représente la valeur centrale d'une série ordonnée.
Elle est particulièrement utile lorsque certaines observations sont exceptionnellement élevées ou faibles.

C. Variance — Variance
La variance mesure la dispersion des observations autour de leur moyenne.
Une variace élevée indique des performances moins homogènes.

D. Standard Deviation — Écart-type
L'écart-type est la racine carrée de la variance.
Plus il est faible, plus les observations sont regroupées autour de la moyenne.

E. Coefficient of Variation — Coefficient de variation
C'est un indicateur particulièrement intéressant pour comparer la régularité de campagnes ayant des moyennes différentes.
Un CV faible indique une dispersion relativement faible par rapport à la moyenne.


## 7. Marketing Recommendations

* La campagne qui possede la meilleure moyenne de converions est **Gamma** de 20.29.
* La campagne la plus stable est **Gamma** avec cv=6.82.
* La campagne qui présente le plus de risques en matière de régularité est **Beta** avec cv=37.01.
* Les dépenses publicitaires n'expliquent pas seules les converions car l'indice de correlation est different de 1 donc il y a d'autres facteurs.
* On recommande d'optimiser la campagne de **Beta** car il a une moyenne de coversion plus faible (17.71) par rapport les autres avec plus de risque en matiere de stabilite (cv=37.01).

## 8. Project Structure

```text
projet7/
│
├── projetweek7.ipynb
└── README.md
```

## 9. Conclusion

Ce projet montre comment les statistiques sont appliques au Marketing Analytics pour comprendre si les performances d'une campagne sont régulières ou très variables, en s'appuyant sur des indicateurs statistiques plutôt que sur de simples impressions.

