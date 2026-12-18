# Chapitre 10 : Réduction de dimension

**Séance 6**, vendredi 18 décembre, matin · **Durée estimée : 50 minutes**, dont 15 de théorie sur slides et 35 de notebooks

Résumer beaucoup de colonnes en peu, pour voir, simplifier un modèle, ou compresser. La séance se termine ensuite par la synthèse du cours (25 minutes, sur slides) et la présentation du devoir 3.

## Objectifs

À la fin de ce chapitre, vous saurez :

- dire ce que fait l'analyse en composantes principales (PCA) : tourner les axes vers là où les données s'étalent, après mise à l'échelle ;
- lire une composante par ses poids et la nommer en langage métier, ou dire qu'on ne sait pas ;
- choisir un nombre de composantes à partir de la variance expliquée ;
- projeter des segments dans le plan des deux premières composantes, et re-segmenter après réduction ;
- placer la PCA dans un pipeline supervisé et mesurer, avec et sans, ce qu'elle change.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | L'analyse en composantes principales | 20 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch10-reduction-dimension/01-pca.ipynb) |
| 2 | Voir, simplifier, compresser | 15 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch10-reduction-dimension/02-visualiser-et-simplifier.ipynb) |

Chaque notebook contient un hack-time toutes les dix minutes environ, et ouvre chaque notion sur le schéma des slides.

## Prérequis

Chapitres 7 (mise à l'échelle), 8 (le pipeline et ses hyperparamètres) et 9 (les segments que l'on projette).

## Pont avec Data Analytics

Data Analytics a cité la réduction de dimension parmi les tâches non supervisées. Ici : la PCA, en pratique, pour voir des segments et dans un pipeline supervisé.

## Sections du plan couvertes

Voir le [chapitre 10 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
