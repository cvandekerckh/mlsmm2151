# Chapitre 9 : Clustering et segmentation

**Séance 6**, vendredi 18 décembre, matin · **Durée estimée : 65 minutes**, dont 20 de théorie sur slides et 45 de notebooks

Trouver des groupes sans savoir ce qu'on cherche, et surtout : décider si le résultat sert à quelque chose.

## Objectifs

À la fin de ce chapitre, vous saurez :

- expliquer en trois gestes comment K-Means forme des groupes, et pourquoi il faut mettre à l'échelle avant ;
- choisir un nombre de groupes en croisant le coude, la silhouette et la contrainte du métier, et dire quand ils ne sont pas d'accord ;
- dire ce que DBSCAN fait que K-Means ne fait pas (des formes quelconques, du bruit), et régler `eps` et `min_samples` ;
- construire un tableau de profils, donner un nom à chaque segment, et le valider par une variable gardée de côté ;
- juger une segmentation sans vérité connue : en interne, en externe, et par le métier.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | K-Means et le choix du nombre de groupes | 25 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch09-clustering/01-kmeans-et-choix-du-nombre-de-groupes.ipynb) |
| 2 | DBSCAN, et des segments qu'on peut nommer | 20 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch09-clustering/02-dbscan-et-segments-nommes.ipynb) |

Chaque notebook contient un hack-time toutes les dix minutes environ, et ouvre chaque notion sur le schéma des slides.

## Prérequis

Chapitres 4 (la malédiction de la dimension) et 7 (combler et mettre à l'échelle).

## Pont avec Data Analytics

Data Analytics a présenté le clustering et K-Means. Ici : K-Means en pratique, DBSCAN, et comment évaluer une segmentation qui n'a pas de bonne réponse.

## Sections du plan couvertes

Voir le [chapitre 9 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
