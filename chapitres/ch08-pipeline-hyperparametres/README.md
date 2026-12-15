# Chapitre 8 : Pipeline complet et optimisation des hyperparamètres

**Séance 5**, mardi 15 décembre, après-midi · **Durée estimée : 55 minutes**, dont 20 de théorie sur slides et 35 de notebook

Régler le pipeline du chapitre 7, prétraitement et modèle ensemble, sans se tromper soi-même.

## Objectifs

À la fin de ce chapitre, vous saurez :

- distinguer un paramètre, appris par `fit`, d'un hyperparamètre, choisi avant ;
- expliquer pourquoi le prétraitement doit être dans le pipeline quand on valide ;
- régler un modèle et son prétraitement par recherche sur grille, à travers le pipeline ;
- dire quand préférer une recherche aléatoire, et ce qu'apporte une recherche guidée comme Optuna ;
- expliquer pourquoi le score qui a servi à choisir n'est pas le score à annoncer, et à quoi sert le jeu de test.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | Recherche d'hyperparamètres à travers le pipeline | 35 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch08-pipeline-hyperparametres/01-recherche-d-hyperparametres.ipynb) |

Le notebook contient un hack-time toutes les dix minutes environ, et ouvre chaque notion sur le schéma des slides.

## Prérequis

Chapitres 4 à 7. La validation croisée, vue au chapitre 4 (sections 4.7 à 4.9), est supposée acquise.

## Pont avec Data Analytics

Data Analytics a présenté le découpage entraînement, validation et test. Ici : un pipeline scikit-learn complet, réglé par recherche sur grille, avec la recherche aléatoire et la recherche guidée (Optuna) en démonstration.

## Sections du plan couvertes

Voir le [chapitre 8 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
