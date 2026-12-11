# Grille de correction : Devoir 2

Note sur 20, ramenée à 25 % de la note finale.

| Axe | Points | Ce qui est regardé |
|---|---|---|
| **Code fonctionnel et reproductible** | 3 | S'exécute de bout en bout dans un environnement vierge. Pipeline propre. Aucune donnée dans le dépôt |
| **Choix méthodologiques** | 7 | Découpage, baseline, validation croisée, pipeline, variables traitées, essai mesuré, réglage |
| **Clarté des explications** | 3 | La comparaison est lisible. Les graphiques se lisent seuls |
| **Interprétation et réflexion critique** | 5 | Choix de la métrique, lecture métier de la matrice de confusion, écart contre bruit, seuil justifié, limites |
| **Qualité du dépôt** | 2 | Historique de commits lisible et étalé |

## Barème détaillé

### Choix méthodologiques : 7 points

| Élément | Points |
|---|---|
| Découpage en entraînement et validation, correctement utilisé | 1 |
| Baseline construite et son score commenté | 1 |
| Métrique principale mesurée par validation croisée, avec moyenne et écart-type | 1 |
| Pipeline unique : tout ce qui apprend des données (imputation, mise à l'échelle, encodage, sélection) est dans le pipeline ; une règle fixe, comme remplacer la sentinelle de `pdays`, peut se faire avant | 1 |
| La sentinelle de `pdays` et les manquants déguisés sont traités, et le choix est justifié | 1 |
| Un essai sur les variables (construction ou retrait), mesuré par validation croisée | 1 |
| Deux modèles réglés par recherche sur grille, en validation croisée | 1 |

**Perte sèche de 2 points** si un réglage ou un modèle est choisi sur son
erreur d'entraînement : le résultat annoncé est alors trop beau.

### Interprétation et réflexion critique : 5 points

| Élément | Points |
|---|---|
| L'accuracy est écartée avec un argument chiffré, et la métrique retenue est justifiée | 1 |
| La matrice de confusion est lue en termes métier, pas en termes de cases | 1 |
| Les comparaisons tiennent compte de l'écart-type : un écart plus petit que le bruit n'est pas présenté comme un gain | 1 |
| Le seuil est choisi par un calcul de coût utilisant la variante individuelle | 1 |
| `REFLEXION.md` substantiel, limites identifiées | 1 |

Un devoir qui rapporte fièrement 89 % d'accuracy sans voir que la baseline en
fait 88,7 % ne peut pas dépasser 2 points sur cet axe.

### Clarté des explications : 3 points

- Un seul tableau de comparaison, même métrique pour les deux modèles (1 pt)
- Graphiques titrés, axes nommés, une phrase de lecture sous chacun (1 pt)
- Conclusion compréhensible par la responsable du centre d'appels (1 pt)

### Code fonctionnel et reproductible : 3 points

| | |
|---|---|
| 3 | S'exécute de bout en bout, pipeline propre, code lisible |
| 2 | S'exécute, mais une étape qui apprend des données (imputation, mise à l'échelle, encodage) est faite hors du pipeline |
| 1 | Une erreur mineure |
| 0 | Ne s'exécute pas, ou dépend d'un fichier local |

### Qualité du dépôt : 2 points

Identique au devoir 1 : cinq commits minimum, étalés, messages explicites,
aucun `.csv`.

## Bonus et malus

Les bonus sont facultatifs : un devoir sans bonus peut obtenir 20.

| | |
|---|---|
| **+1** | Un modèle d'ensemble (Random Forest, XGBoost), ajouté au tableau et comparé honnêtement |
| **+1** | Interprétation du modèle (coefficients, importances) reliée au métier |
| **-2** | Variante individuelle non utilisée |
| **-2** | Usage d'IA non déclaré alors qu'il est manifeste |
| **0** | Incapacité à expliquer son propre code lors d'une vérification orale |
