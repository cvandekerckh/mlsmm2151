# Chapitre 4 : Fondements du supervisé et validation

**Séance 3**, mardi 1er décembre, après-midi · **Durée estimée : 60 minutes**

Le cadre commun à tout modèle supervisé, dans l'ordre des slides : ce qu'on prédit, à quoi on compare un modèle, comment il apprend par cœur, les deux façons de se tromper (biais et variance), puis la réponse : découper, valider, croiser. Le jeu de test, les fuites de données et la grille de diagnostic sont traités dans les slides du chapitre.

Le modèle utilisé est le plus simple qui soit, une régression linéaire : le chapitre 6 l'ouvrira. Le réglage des hyperparamètres vient au chapitre 8.

## Notebooks

| # | Notebook | Durée | Ouvrir |
|---|---|---|---|
| 1 | Une cible, une baseline, et le par cœur | 30 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch04-fondements-validation/01-cible-baseline-surapprentissage.ipynb) |
| 2 | Découper et valider | 30 min | [Colab](https://colab.research.google.com/github/cvandekerckh/mlsmm2151/blob/main/chapitres/ch04-fondements-validation/02-decouper-et-valider.ipynb) |

Chaque notebook compte deux hack-times de sept minutes.

## Objectifs

À la fin de ce chapitre, vous saurez :

- séparer une cible de ses variables explicatives, et construire une baseline ;
- reconnaître un modèle qui a appris par cœur, et distinguer le biais de la variance ;
- mettre des données de côté, et choisir un modèle sur son erreur de validation ;
- mesurer une erreur par validation croisée, et choisir la variante qui convient (K blocs, leave-one-out, temporelle).

## Prérequis

Chapitre 3.

## Pont avec Data Analytics

Data Analytics a défini l'apprentissage supervisé, le découpage entraînement, validation et test, le sur-apprentissage et la validation croisée. Ici, vous les faites, et vous voyez un modèle parfait sur neuf annonces faire cinq fois pire qu'une médiane sur les autres.

## Sections du plan couvertes

Voir le [chapitre 4 de `plan.md`](../../plan.md).

## Corrigés

Publiés dans `corriges/` après la séance.
