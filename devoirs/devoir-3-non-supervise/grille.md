# Grille de correction : Devoir 3

Note sur 20, ramenée à 10 % de la note finale.

| Axe | Points | Ce qui est regardé |
|---|---|---|
| **Code fonctionnel et reproductible** | 3 | S'exécute de bout en bout dans un environnement vierge. Aucune donnée dans le dépôt |
| **Choix méthodologiques** | 6 | Préparation, mise à l'échelle, choix du nombre de segments, PCA correctement appliquée |
| **Clarté des explications** | 3 | Graphiques lisibles, tableau de profils clair |
| **Interprétation et réflexion critique** | 6 | Segments nommés et interprétés, validation externe, limites assumées |
| **Qualité du dépôt** | 2 | Historique de commits lisible et étalé |

C'est le devoir où l'interprétation pèse le plus lourd. En apprentissage non
supervisé, un résultat qu'on ne sait pas expliquer ne vaut rien.

## Barème détaillé

### Choix méthodologiques : 6 points

| Élément | Points |
|---|---|
| Codes non documentés traités et justifiés | 1 |
| Mise à l'échelle faite, **et son effet démontré** sur un exemple | 1 |
| Nombre de segments choisi par au moins deux critères croisés | 2 |
| DBSCAN appliqué et comparé sérieusement à K-Means | 1 |
| PCA appliquée correctement, nombre de composantes justifié | 1 |

Les 2 points sur le nombre de segments demandent d'affronter les désaccords
entre critères. Un coude lu à l'œil sans autre argument vaut 1 point.

### Interprétation et réflexion critique : 6 points

| Élément | Points |
|---|---|
| Les composantes principales sont interprétées en langage métier | 1 |
| Tableau de profils construit et lu | 1 |
| Chaque segment porte un nom parlant et justifié par les données | 1 |
| Validation externe par `default_next_month`, comparée au taux global | 1 |
| Une action commerciale concrète par segment | 1 |
| `REFLEXION.md` substantiel, limites assumées | 1 |

**Zéro sur cet axe** si `default_next_month` a servi à construire les segments :
le devoir n'est alors plus un exercice non supervisé.

Reconnaître qu'un segment n'est pas interprétable, et expliquer pourquoi, ne
coûte aucun point. Inventer une interprétation flatteuse d'un segment qui n'en a
pas en coûte.

### Clarté des explications : 3 points

- La projection PCA des segments est lisible : axes nommés, légende, une phrase de lecture (1 pt)
- Le tableau de profils se lit sans le code (1 pt)
- Conclusion compréhensible par une équipe marketing (1 pt)

### Code fonctionnel et reproductible : 3 points

Identique aux devoirs précédents. Zéro si le notebook dépend d'un fichier local.

### Qualité du dépôt : 2 points

Cinq commits minimum, étalés, messages explicites, aucun `.csv`.

## Bonus et malus

| | |
|---|---|
| **+1** | Une méthode de clustering au-delà des deux demandées, correctement comparée |
| **+1** | Analyse de stabilité : les segments tiennent-ils si on change la graine ou l'échantillon ? |
| **-2** | Variante individuelle non utilisée |
| **-2** | Usage d'IA non déclaré alors qu'il est manifeste |
| **0** | Incapacité à expliquer son propre code lors d'une vérification orale |
