# Devoir 2 : Modélisation supervisée

**Matière** : chapitres 4 à 8 · **Poids** : 25 % de la note finale
**Publié** le 1er décembre · **Dû le lundi 4 janvier à 23h59**

Règles communes, garde-fous IA et modalités de remise :
[`../README.md`](../README.md).

> **Organisez-vous.** Le devoir se fait en deux temps.
>
> - **Dès le 1er décembre** (chapitres 4 et 5) : les parties 1 et 2, avec un
>   modèle simple et les colonnes numériques seulement.
> - **Après le 15 décembre** (chapitres 6 à 8) : les parties 3 à 5.
>
> Comptez une douzaine d'heures au total. Ce n'est pas un concours de score :
> cinq parties courtes, bien faites et bien expliquées, valent mieux qu'un
> modèle sophistiqué.

---

## Le contexte

Une banque portugaise mène des campagnes de télémarketing pour vendre des dépôts
à terme. Chaque appel coûte du temps, et le taux de succès est faible. La
responsable du centre d'appels vous demande :

> « On appelle 40 000 personnes pour 4 500 souscriptions. Est-ce qu'on peut
> savoir à l'avance qui vaut la peine d'être appelé ? Et surtout, est-ce que je
> peux faire confiance à votre chiffre ? »

La seconde question est la vraie question, et c'est celle sur laquelle porte
l'essentiel de la note.

## Les données

Le notebook fourni charge les données et tire votre variante :

```python
sujet = mon_sujet(MATRICULE)
appels = charger("devoir2").sample(
    frac=sujet["fraction_echantillon"], random_state=sujet["graine_echantillon"]
)
appels = appels.drop(columns="duration")
```

41 188 appels au départ, 19 variables explicatives, une cible binaire `y`.
Décrites dans
[le codebook](https://github.com/cvandekerckh/mlsmm2151/blob/main/data/devoirs/codebook.md).

La colonne `duration`, la durée de l'appel, est retirée pour vous : elle n'est
connue qu'une fois l'appel terminé, et ne peut donc pas servir à décider qui
appeler.

**11,3 % de la cible vaut `yes`.** Ce déséquilibre structure tout le devoir.

`mon_sujet` vous attribue un **sous-échantillon** et un **coût relatif des
erreurs** qui vous sont propres : vos chiffres ne seront pas ceux de votre
voisin. Le coût intervient à la partie 5.

---

## Le travail demandé

### 1. Cadrer (chapitre 4) · *dès le 1er décembre*

- Transformez la cible en 0 et 1.
- Découpez vos appels en un jeu d'**entraînement** et un jeu de **validation**
  (80 % et 20 %).
- Construisez une **baseline** et donnez son score.

> La baseline n'est pas une formalité. Sur ce jeu de données, elle atteint
> environ 88,7 % d'accuracy. Si vous ne voyez pas pourquoi, ne passez pas à la
> suite.

### 2. Un premier modèle, évalué honnêtement (chapitres 4 et 5) · *dès le 1er décembre*

- Entraînez une **régression logistique** sur les colonnes numériques
  seulement (une piste : `select_dtypes("number")`).
- **Choisissez une métrique principale qui n'est pas l'accuracy**, et dites
  pourquoi en une phrase, chiffres à l'appui. Vous la garderez jusqu'à la fin.
- Mesurez-la par **validation croisée** : une moyenne et un écart-type.
- Affichez une **matrice de confusion** sur votre jeu de validation et
  lisez-la en termes métier : qui sont
  les faux positifs, qui sont les faux négatifs, lesquels coûtent le plus cher
  ici ?

### 3. Préparer les variables (chapitre 7) · *après le 15 décembre*

Jusqu'ici vous avez ignoré la moitié des colonnes. Construisez **un seul
`Pipeline`** scikit-learn qui prépare les variables puis entraîne le modèle :

- encodage des variables catégorielles, mise à l'échelle des numériques ;
- un traitement pour la **valeur sentinelle** de `pdays` et pour les
  **manquants déguisés** (voir le codebook) : dites ce que vous décidez, et
  pourquoi ;
- **un essai de votre choix** : une variable que vous construisez, ou des
  variables que vous retirez.

Mesurez chaque étape par validation croisée, avec la métrique de la partie 2.
Qu'est-ce qui apporte quelque chose, qu'est-ce qui n'apporte rien ? Un essai
qui n'améliore rien, rapporté honnêtement, a la même valeur qu'un essai qui
marche.

### 4. Comparer deux modèles et les régler (chapitres 6 et 8) · *après le 15 décembre*

- Comparez **deux modèles** dans votre pipeline : une régression logistique et
  un arbre de décision.
- Réglez **au moins un hyperparamètre de chacun** par recherche sur grille
  (`GridSearchCV`), en validation croisée.
- Présentez le résultat dans **un seul tableau** : modèle, réglage retenu,
  score moyen, écart-type.
- L'écart entre vos deux modèles dépasse-t-il le bruit de la mesure ? Lequel
  gardez-vous, et pour quelle raison ?

Un modèle d'ensemble (forêt aléatoire, boosting) est **facultatif** : voir les
bonus de la grille.

> Piège classique : choisir un réglage sur son erreur d'entraînement. Le
> réglage le plus libre gagne toujours, et il a souvent appris par cœur.

### 5. Décider et conclure (chapitre 5) · *après le 15 décembre*

Un modèle de classification produit une probabilité. Le seuil qui la transforme
en décision est un **choix métier**, pas un 0,5 par défaut.

- Avec le **coût relatif des erreurs attribué par `mon_sujet`**, calculez le
  coût total pour une gamme de seuils, sur votre jeu de validation, et
  retenez le seuil le moins coûteux.
- Traduisez ce seuil en une phrase opérationnelle : sur votre jeu de
  validation, combien de clients appeler, pour combien de souscriptions ?

> **Une limite à connaître.** Vous choisissez le seuil sur votre jeu de
> validation, et vous annoncez le résultat sur ce même jeu : le chiffre est
> donc un peu trop beau. En conditions réelles, on le vérifierait sur un jeu
> de test jamais utilisé (voir les slides du chapitre 4). Ce n'est pas demandé
> ici, mais dites-le dans votre conclusion.
- Concluez en **une demi-page**, adressée à la responsable du centre
  d'appels : votre recommandation, le gain attendu et ses hypothèses, ce dont
  il faut se méfier, et votre réponse à sa question : *est-ce que je peux
  faire confiance à votre chiffre ?*

---

## Livrables

- `notebook.ipynb` complété, qui **s'exécute de bout en bout** ;
- `REFLEXION.md` rempli (obligatoire) ;
- au moins **cinq commits** répartis dans le temps ;
- **aucun fichier de données** dans le dépôt.

## Checklist avant de rendre

- [ ] `Redémarrer et tout exécuter` : aucune erreur.
- [ ] La métrique principale n'est pas l'accuracy, et elle est la même partout.
- [ ] Tout ce qui apprend des données est dans le pipeline ; seules des règles fixes (comme remplacer la sentinelle de `pdays`) sont faites avant.
- [ ] La comparaison des deux modèles tient dans un tableau.
- [ ] Le seuil de décision est justifié par un calcul de coût.
- [ ] `REFLEXION.md` répond aux quatre questions.

La grille de correction détaillée est dans [`grille.md`](grille.md).
