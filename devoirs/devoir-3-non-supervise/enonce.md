# Devoir 3 : Apprentissage non supervisé

**Matière** : chapitres 9 et 10 · **Poids** : 10 % de la note finale
**Publié** le 18 décembre · **Dû le dimanche 10 janvier à 23h59**

Règles communes, garde-fous IA et modalités de remise :
[`../README.md`](../README.md).

---

## Le contexte

Vous travaillez pour l'émetteur d'une carte de crédit à Taïwan. Le service
marketing veut arrêter de traiter ses 30 000 porteurs de carte de la même façon.

> « On voudrait des profils de clients. Pas quinze : quelques-uns, qu'on
> puisse expliquer à une équipe commerciale en cinq minutes et sur lesquels on
> puisse construire des offres différentes. »

Le nombre exact que le marketing accepte dépend de votre sujet : `mon_sujet`
vous donne une fourchette (`segments_min`, `segments_max`), et votre choix
final doit s'y trouver.

Notez ce qui est demandé : des profils **utilisables**, pas des clusters
mathématiquement optimaux. Ce sont deux choses différentes, et c'est tout
l'enjeu du devoir.

**Il n'y a pas de bonne réponse.** Personne ne connaît les « vrais » segments.
Vous serez évalué sur la solidité de votre démarche et sur votre capacité à
défendre le résultat que vous proposez.

## Les données

```python
from sujet import mon_sujet
sujet = mon_sujet("VOTRE_MATRICULE")

!curl -fsSL -o donnees.py https://raw.githubusercontent.com/cvandekerckh/mlsmm2151/main/utils/donnees.py
from donnees import charger

clients = charger("devoir3")
```

30 000 clients, 25 colonnes couvrant six mois de comportement de paiement.
Décrites dans
[le codebook](https://github.com/cvandekerckh/mlsmm2151/blob/main/data/devoirs/codebook.md).

**Deux colonnes sont interdites au clustering** :

- `ID`, qui est un identifiant et non un comportement ;
- `default_next_month`, qui servira uniquement à **valider** vos segments à la
  fin. L'utiliser pour les construire transformerait ce devoir en classification
  supervisée, ce qu'il n'est pas.

`mon_sujet` vous attribue un **sous-échantillon** et une **contrainte sur le
nombre de segments** qui vous sont propres.

---

## Le travail demandé

### 1. Préparer (chapitres 3, 7 et 9)

- Traitez les **codes non documentés** de `EDUCATION`, `MARRIAGE` et des
  colonnes `PAY_`. Justifiez votre décision.
- Les montants et les âges sont sur des échelles incomparables. **Mettez à
  l'échelle**, et expliquez pourquoi K-Means y est particulièrement sensible.
  Montrez, avec un exemple concret, ce que donnerait un K-Means sans mise à
  l'échelle.
- Facultatif : les distributions de montants sont très asymétriques. Vous pouvez
  tester une transformation (un logarithme, par exemple) et regarder si elle
  change les segments obtenus.

### 2. Segmenter avec K-Means (chapitre 9)

- Appliquez K-Means en faisant varier le nombre de segments.
- **Choisissez ce nombre** en croisant au moins deux approches : méthode du
  coude, score de silhouette, et la contrainte métier (la fourchette de votre
  sujet).
- Quand les critères ne sont pas d'accord entre eux, **dites-le** et tranchez en
  expliquant votre arbitrage. C'est le cas normal, pas un échec.

### 3. Comparer avec DBSCAN (chapitre 9)

Appliquez DBSCAN aux mêmes données. Comparez avec K-Means :

- combien de groupes chaque méthode trouve-t-elle ?
- que fait DBSCAN des points que K-Means force dans un groupe ?
- laquelle des deux répond le mieux à la demande du marketing, et pourquoi ?

### 4. Réduire la dimension (chapitre 10)

Les 18 colonnes de comportement mensuel sont très corrélées entre elles.

- Appliquez une **PCA**. Combien de composantes faut-il pour conserver l'essentiel
  de la variance ?
- **Interprétez les deux ou trois premières composantes** : que mesurent-elles,
  en langage métier ?
- **Visualisez vos segments** dans le plan des deux premières composantes.
- Refaites une segmentation **après** réduction. Les segments changent-ils ?
  Lequel des deux résultats retenez-vous, et pourquoi ?

### 5. Valider et décrire les segments

C'est ce qui sépare une segmentation utile d'un exercice de calcul.

- Construisez un **tableau de profils** : une ligne par segment, ses effectifs,
  et les variables qui le caractérisent le mieux.
- **Donnez un nom parlant à chaque segment.** Pas « cluster 2 », mais quelque
  chose comme « bons payeurs à faible utilisation ».
- **Validation externe** : calculez le taux de `default_next_month` dans chaque
  segment et comparez-le au taux global de 22,1 %. Des segments qui séparent
  nettement le risque sont un signe qu'ils capturent quelque chose de réel.
- Dites franchement si un de vos segments **n'est pas interprétable**. C'est une
  information, pas une faute.

### 6. Conclure

Une page maximum, adressée au service marketing :

- vos segments, nommés et décrits en une phrase chacun ;
- une action commerciale concrète par segment ;
- ce dont il faut se méfier : sur quoi votre segmentation repose-t-elle, et
  qu'est-ce qui la ferait bouger ?

---

## Livrables

- `notebook.ipynb` complété, qui **s'exécute de bout en bout** ;
- `REFLEXION.md` rempli (obligatoire) ;
- au moins **cinq commits** répartis dans le temps ;
- **aucun fichier de données** dans le dépôt.

## Checklist avant de rendre

- [ ] `Redémarrer et tout exécuter` : aucune erreur.
- [ ] `default_next_month` et `ID` n'ont **jamais** servi à construire les
      segments.
- [ ] La mise à l'échelle est faite, et son effet est démontré.
- [ ] Le nombre de segments est choisi par au moins deux critères croisés.
- [ ] Chaque segment a un nom parlant.
- [ ] La conclusion propose une action par segment.

La grille de correction détaillée est dans [`grille.md`](grille.md).
