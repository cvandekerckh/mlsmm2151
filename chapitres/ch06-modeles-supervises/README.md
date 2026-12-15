# Chapitre 6 : Modèles supervisés

**Séance 4**, mardi 15 décembre, matin · **Durée estimée : 150 minutes**, dont 60 de théorie sur slides et 90 de notebooks

Les modèles les plus utilisés en data science, du plus simple au plus souple. Chacun arrive avec le problème qu'il résout, son idée, un peu de maths, et une étiquette : régression, classification, ou les deux.

## Objectifs

À la fin de ce chapitre, vous saurez :

- dire, pour chaque modèle, s'il sert en régression, en classification ou aux deux, et à quelle famille il appartient ;
- expliquer en une phrase comment chacun prédit : une somme pondérée, des voisins, une marge, une suite de questions, des couches ;
- lire les coefficients d'un modèle linéaire, et dire ce que la régularisation leur fait ;
- distinguer bagging (Random Forest) et boosting (XGBoost), et ce que chacun corrige ;
- comparer plusieurs modèles en validation croisée, et choisir en pesant le score contre la lisibilité.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | Modèles linéaires : régression linéaire, régularisation, régression logistique | 25 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch06-modeles-supervises/01-modeles-lineaires.ipynb) |
| 2 | Modèles à distances : KNN et SVM | 20 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch06-modeles-supervises/02-voisins-et-marges.ipynb) |
| 3 | Arbres et ensembles : arbre de décision, Random Forest, XGBoost | 30 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch06-modeles-supervises/03-arbres-et-ensembles.ipynb) |
| 4 | Réseaux de neurones, et quel modèle choisir | 15 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch06-modeles-supervises/04-reseaux-de-neurones-et-choix.ipynb) |

Chaque notebook contient un hack-time toutes les dix minutes environ, et ouvre chaque modèle sur le schéma des slides.

## Prérequis

Chapitres 4 et 5.

## Pont avec Data Analytics

Data Analytics a présenté la régression, la classification et l'optimisation. Ici : les modèles en code, de la régression linéaire aux réseaux de neurones, comparés avec les outils des chapitres 4 et 5.

## Sections du plan couvertes

Voir le [chapitre 6 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
