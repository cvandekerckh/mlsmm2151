# Chapitre 7 : Feature engineering et feature selection

**Séance 5**, mardi 15 décembre, après-midi · **Durée estimée : 65 minutes**, dont 15 de théorie sur slides et 50 de notebooks

Transformer, créer et choisir les variables. Au chapitre 6, tous les modèles butaient sur les mêmes huit colonnes : ici, on ouvre les autres, et chaque geste se juge par ce que le modèle y gagne.

## Objectifs

À la fin de ce chapitre, vous saurez :

- encoder une variable catégorielle, et combler les valeurs manquantes du chapitre 3 sans fuite de données ;
- mettre les variables à l'échelle, et dire quels modèles en ont besoin et pourquoi ;
- réunir le prétraitement et le modèle dans un seul `Pipeline` scikit-learn ;
- créer une variable à partir d'une hypothèse, et mesurer ce qu'elle apporte en validation croisée ;
- donner cinq raisons de retirer une variable, et comparer trois façons de choisir : par filtre, par le modèle, par essais.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | Feature engineering : encoder, combler, mettre à l'échelle, créer | 30 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch07-feature-engineering-selection/01-feature-engineering.ipynb) |
| 2 | Feature selection : choisir ses variables, trois familles de méthodes | 20 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch07-feature-engineering-selection/02-feature-selection.ipynb) |

Chaque notebook contient un hack-time toutes les dix minutes environ, et ouvre chaque notion sur le schéma des slides.

## Prérequis

Chapitres 3 à 6. Les modèles du chapitre 6 servent ici à mesurer ce qu'une transformation apporte.

## Pont avec Data Analytics

Data Analytics a présenté la standardisation des données et l'extraction de variables. Ici : encodage, mise à l'échelle, création et sélection de variables, dans un pipeline scikit-learn qui rend ces transformations rejouables.

## Sections du plan couvertes

Voir le [chapitre 7 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
