# Data Science – Table des matières

Les **chapitres** structurent la matière, les **séances** structurent le temps.
Les chapitres sont numérotés dans l'ordre des séances, et chacun porte la séance
à laquelle il est traité. Le calendrier complet est dans le [README](README.md).

---

## Partie I – Outils et environnement du Data Scientist

### Chapitre 1 – Le projet fil rouge *(séance 1, ven 13/11 matin)*

#### 1.1. La data science aujourd'hui, et ce qu'un algorithme y fait

* Des données aux décisions
* Règle écrite à la main, règle apprise sur des exemples

#### 1.2. Les trois paradigmes, en pratique

* Apprentissage supervisé : régression et classification
* Apprentissage non supervisé
* Apprentissage par renforcement, non traité

#### 1.3. Le projet fil rouge : des données réelles, deux questions

* Le contexte et les deux questions du revenue management
* Premier contact avec les données brutes
* Les deux cibles dans la table de modélisation

---

### Chapitre 2 – Reproductibilité et développement professionnel *(séance 1, ven 13/11 matin, puis séance 2, ven 27/11 matin pour 2.5 à 2.7)*

#### 2.1. Organisation d’un projet de Data Science

#### 2.2. Gestion des dépendances et environnements virtuels (pip, uv, pyenv : aperçu)

#### 2.3. Notebooks versus scripts Python, Colab versus machine locale

#### 2.4. Où vivent les données : jamais dans un dépôt git

#### 2.5. Git et GitHub

#### 2.6. Le cycle de travail avec un notebook : Colab exécute, GitHub Desktop enregistre

Suivi en séance du tutoriel du devoir 1 (`devoirs/devoir-1-preparation/tutoriel.md`, 45 minutes), qui couvre aussi les modalités de remise.

#### 2.7. Pour aller plus loin : branches, pull requests, et le dossier `students/`

---

---

## Partie II – Préparation des données

### Chapitre 3 – Exploration et nettoyage des données *(séance 2, ven 27/11 matin)*

#### 3.1. Analyse exploratoire des données (EDA)

#### 3.2. Contrôle qualité des données

#### 3.3. Gestion des valeurs manquantes

#### 3.4. Détection et traitement des doublons

#### 3.5. Détection et traitement des valeurs aberrantes

#### 3.6. Traitement des variables temporelles

Les 50 dernières minutes de la séance : démarrage du devoir 1 dans le notebook du devoir (partie 1, premier commit).

---

---

## Partie III – Apprentissage supervisé

### Chapitre 4 – Fondements du supervisé et validation *(séance 3, mar 01/12 après-midi)*

Le modèle y est une simple régression linéaire, utilisée sans l'ouvrir : on
apprend d'abord à juger un résultat, les modèles s'ouvrent au chapitre 6.

#### 4.1. La cible et les variables

#### 4.2. La baseline et un premier modèle

#### 4.3. Apprendre par cœur : sous-apprentissage et surapprentissage

#### 4.4. Le compromis biais-variance

#### 4.5. Découper avant d'apprendre

#### 4.6. Deux erreurs à comparer

#### 4.7. La limite d'un seul découpage

#### 4.8. La validation croisée (Cross Validation)

#### 4.9. Les variantes : K blocs, leave-one-out, temporelle

Dans les slides seulement : le jeu de test ouvert une seule fois, les fuites de
données (Data Leakage), et la grille « deux erreurs, trois diagnostics ».

---

### Chapitre 5 – Évaluation des modèles *(séance 3, mar 01/12 après-midi)*

#### 5.1. Un nombre ou une classe : deux familles de métriques

#### 5.2. Trois métriques de régression

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* Coefficient de détermination (R²)

#### 5.3. Lire les erreurs : où le modèle se trompe-t-il ?

#### 5.4. L'accuracy et son piège : le déséquilibre des classes

#### 5.5. Matrice de confusion, erreurs de type 1 et 2, recall et précision

#### 5.6. Le F-score

#### 5.7. Seuil de décision et compromis entre erreurs

#### 5.8. La courbe ROC (Receiver Operating Characteristic), l'AUC (Area Under the Curve) et la courbe précision-recall

#### 5.9. Choisir la métrique avant le modèle

Le reste de la séance : lancement du devoir 2.

---

### Chapitre 6 – Modèles supervisés *(séance 4, mar 15/12 matin)*

Huit modèles, du plus simple au plus souple. Chacun porte une étiquette :
**[régression]**, **[classification]** ou **[les deux]**. Quand un modèle fait
les deux, scikit-learn en donne deux versions, nommées entre parenthèses.

**Les modèles linéaires : une somme pondérée**

#### 6.1. Régression linéaire **[régression]**

* Un coefficient par variable, et comment le lire

#### 6.2. Régularisation **[régression]**

* Le problème : des coefficients qui s'emballent, soit le surapprentissage du chapitre 4
* Ridge (L2), Lasso (L1), Elastic Net

#### 6.3. Régression logistique **[classification]**

* De la somme pondérée à une probabilité, puis à une classe par le seuil du chapitre 5
* La même régularisation, réglée par `C`

**Les modèles à distances : ressembler à ses voisins**

#### 6.4. K plus proches voisins, KNN **[les deux]** (`KNeighborsRegressor`, `KNeighborsClassifier`)

* Moyenne des voisins en régression, vote des voisins en classification
* `k` comme bouton de liberté, et la mise à l'échelle obligatoire

#### 6.5. Machines à vecteurs de support, SVM **[les deux]** (`SVR`, `SVC`)

* La marge, puis le noyau pour les frontières non linéaires
* Surtout utilisées en classification

**Les arbres et leurs ensembles : une suite de questions**

#### 6.6. Arbre de décision **[les deux]** (`DecisionTreeRegressor`, `DecisionTreeClassifier`)

* Moyenne de la feuille en régression, classe majoritaire en classification
* `max_depth` : un arbre profond apprend par cœur

#### 6.7. Random Forest **[les deux]** (`RandomForestRegressor`, `RandomForestClassifier`)

* Le bagging : beaucoup d'arbres sur des échantillons tirés au hasard, dont on fait la moyenne

#### 6.8. XGBoost **[les deux]** (`XGBRegressor`, `XGBClassifier`)

* Le boosting : des arbres ajoutés un à un, chacun corrigeant les erreurs des précédents

**Les réseaux de neurones : des couches de sommes pondérées**

#### 6.9. Réseau de neurones **[les deux]** (`MLPRegressor`, `MLPClassifier`)

* Des régressions logistiques empilées en couches
* Puissant sur les images et le texte, rarement le meilleur sur un tableau

#### 6.10. Quel modèle pour quel problème ?

* Un tableau de synthèse : type de problème, interprétabilité, besoin de mise à l'échelle, coût de calcul
* Interpréter : coefficients, règles d'un arbre, importance des variables

---

### Chapitre 7 – Feature engineering et feature selection *(séance 5, mar 15/12 après-midi)*

Transformer, créer et choisir les variables. Chaque geste se juge de la même
façon : même modèle, avec et sans lui, en validation croisée (chapitre 4).

#### 7.1. Le constat : huit colonnes sur trente

* Du texte, des trous, des colonnes jamais essayées

#### 7.2. Encodage et valeurs manquantes

* Encodage one-hot des variables catégorielles, et le piège de l'ordre inventé
* Les valeurs manquantes ont été vues au chapitre 3 (section 3.3) : ici, la
  valeur qui comble est apprise dans le pipeline, sur l'entraînement seulement

#### 7.3. Mise à l'échelle (scaling)

* Standardisation : retirer la moyenne, diviser par l'écart-type
* Indispensable pour les modèles à distances (KNN, SVM), les réseaux de
  neurones et les modèles pénalisés (Ridge, Lasso, régression logistique)
* Inutile pour les arbres et leurs ensembles, sans effet sur les prédictions
  d'une régression linéaire simple

#### 7.4. Pipeline de prétraitement avec scikit-learn

* `ColumnTransformer` : un traitement par type de colonne
* Prétraitement et modèle dans un seul `Pipeline`

#### 7.5. Création de variables

* Une variable naît d'une hypothèse, et son gain se mesure

#### 7.6. Pourquoi retirer une variable

* Constante, identifiant, redondante, peu prédictive (par milliers, elle dégrade le modèle), fuite

#### 7.7. Trois familles de méthodes de sélection

* Filtre (`SelectKBest`), intégrée (Lasso, importances d'une forêt), enveloppe (`RFE`)

#### 7.8. Comparer les méthodes

* Il en existe beaucoup d'autres : on les juge toutes de la même façon, avec et sans

---

### Chapitre 8 – Pipeline complet et optimisation des hyperparamètres *(séance 5, mar 15/12 après-midi)*

La validation croisée (sections 4.7 à 4.9) est supposée acquise.

#### 8.1. Le pipeline complet : prétraitement et modèle dans un seul objet

* Le prétraitement du chapitre 7, suivi d'un modèle du chapitre 6
* Évalué en validation croisée, il est réajusté à chaque bloc : aucune fuite

#### 8.2. Paramètres et hyperparamètres

#### 8.3. Recherche d'hyperparamètres

* Recherche sur grille (`GridSearchCV`)
* Recherche aléatoire (`RandomizedSearchCV`)
* Recherche guidée, où chaque essai sert à choisir le suivant (Optuna) : en démonstration
* Régler à la fois le prétraitement et le modèle, à travers le pipeline

#### 8.4. Le piège : choisir et évaluer sur les mêmes données

* Le score qui a servi à choisir n'est plus une estimation honnête
* Le jeu de test, ouvert une seule fois ; la validation imbriquée est seulement citée

---

### Interlude – Travailler sur sa machine, avec VS Code et uv *(séance 5, mar 15/12 après-midi)*

Pas un chapitre : un tutoriel pratique et facultatif, sans notebook ni matière d'examen, [`tutoriel-vscode.md`](tutoriel-vscode.md). On y apprend à :

* Installer VS Code et uv
* Installer l'environnement d'un projet avec `uv sync`, à partir du `pyproject.toml` et du `uv.lock` fournis
* Exécuter un notebook, puis commit et push

---

---

## Partie IV – Apprentissage non supervisé

### Chapitre 9 – Clustering et segmentation *(séance 6, ven 18/12 matin)*

#### 9.1. Objectifs du clustering

* La même table, sans la colonne réponse : des groupes d'annonces qui se ressemblent
* Groupe, cluster, segment : trois mots pour la même chose ; colonne = axe, ligne = point

#### 9.2. K-Means

* Trois gestes répétés : placer k centres, affecter chaque point au plus proche, recentrer
* La mise à l'échelle d'abord : sans elle, la colonne la plus étalée décide seule (renvoi au chapitre 7)
* `n_init`, `random_state` : le résultat dépend du tirage de départ

#### 9.3. Évaluation de la qualité des clusters

* Le coude : l'inertie selon k, souvent flou
* La silhouette : a, b, s = (b − a) / max(a, b), de −1 à 1
* Trois juges rarement d'accord : coude, silhouette, métier ; on dit le désaccord et on tranche

#### 9.4. DBSCAN

* Ce que K-Means ne sait pas faire : des formes quelconques, des points isolés
* Un rayon `eps`, un minimum de voisins `min_samples` : cœur, bordure, bruit
* K-Means contre DBSCAN ; en beaucoup de dimensions, la densité se dilue
* Cités seulement : classification hiérarchique et dendrogramme, mélanges gaussiens

#### 9.5. Application : des segments qu'on peut nommer et valider

* Le tableau de profils, un nom parlant par segment
* Trois juges d'une segmentation : interne (silhouette), externe (une variable gardée de côté), métier
* Un segment qu'on ne sait pas nommer, on le dit

---

---

## Partie V – Représentation et réduction de dimension

### Chapitre 10 – Réduction de dimension *(séance 6, ven 18/12 matin)*

#### 10.1. Motivation et cas d'usage

* Des colonnes qui disent la même chose : quatre colonnes de taille, une information
* Résumer sans perdre l'essentiel, pour voir, simplifier, compresser

#### 10.2. Analyse en composantes principales (PCA)

* Tourner les axes vers là où les points s'étalent ; combler et mettre à l'échelle d'abord
* Une composante est une somme pondérée des colonnes : lire les poids, trouver le mot
* Combien en garder : la variance expliquée et son cumul
* Interpréter en langage métier, ou avouer qu'on ne sait pas ; le signe est arbitraire

#### 10.3. Visualisation de données multidimensionnelles

* Les segments du chapitre 9 projetés dans le plan des deux premières composantes
* Re-segmenter après réduction : les segments changent-ils ?

#### 10.4. Réduction de dimension dans un pipeline supervisé

* La PCA est un `fit` : une étape du pipeline, `pca__n_components` dans la grille (renvoi au chapitre 8)
* Mesurer avec et sans : ici, elle simplifie sans faire gagner

#### 10.5. Compression et simplification des données

* Garder n nombres par ligne au lieu de p, reconstruire approximativement (slides et défi)
* Limites : linéaire, moins lisible qu'une colonne ; t-SNE et UMAP cités, pour voir seulement

---

## Note sur l'ordre des chapitres

**Le cours a été resserré en novembre et décembre 2026**, pour tenir en six
séances sans les surcharger. Ont été retirés : le stacking, le traitement du
déséquilibre de classes (pondération, rééchantillonnage), le backtesting et
l'évaluation des probabilités. Le déséquilibre reste vu au chapitre 5, par ses
effets sur l'accuracy et par le choix du seuil. La validation croisée est vue avec les
fondements (chapitre 4), où la validation temporelle est seulement décrite.
Les chapitres sont numérotés dans l'ordre des séances.

L'ordre d'enseignement suit une logique : le cadre d'abord, les modèles
ensuite, les variables et le réglage après.

**Le cadre (chapitres 4 et 5) vient avant les modèles (chapitre 6).** À la
séance 3, on apprend à découper, à comparer à une baseline, à valider et à
évaluer, avec les modèles les plus simples, une régression linéaire puis une
régression logistique, utilisés sans les ouvrir. Ce choix a un prix : on
juge un modèle dont on ne sait pas encore comment il apprend. En échange,
quand les modèles s'ouvrent à la séance 4, chacun est jugé correctement dès sa
première apparition, et le devoir 2 peut démarrer le 1er décembre.

**Tous les modèles tiennent en une séance (chapitre 6).** La séance 4 les
présente par familles, du plus simple au plus souple : linéaires, à
distances, arbres et ensembles, réseaux de neurones. Random Forest et XGBoost
y suivent directement l'arbre de décision qu'ils combinent. Chaque modèle est
étiqueté régression, classification ou les deux.

**La séance 5 est orientée variables, puis réglage (chapitres 7 et 8).**
Encoder, mettre à l'échelle, créer ou sélectionner une variable ne se
justifie que par ce que le modèle y gagne : le chapitre 7, feature
engineering et feature selection, vient donc après les modèles. Le chapitre 8 réunit prétraitement et modèle dans un pipeline
complet, parce que c'est cet objet entier que l'on règle : la recherche
d'hyperparamètres n'a aucun sens sans validation croisée (chapitre 4), et
elle n'est honnête que si le prétraitement est réajusté à chaque bloc.

**Le tutoriel VS Code est un interlude, pas un chapitre.** Il ne porte aucune
matière d'examen et ne prend pas de numéro. Il se place au milieu de la
séance 5, juste avant la pause : une installation qui traîne déborde sur la
pause, pas sur le cours. On y apprend à exécuter un notebook sur sa propre
machine, avec VS Code et uv, en prenant le dépôt du devoir 2 pour exemple. Il
est facultatif : le devoir 2 peut tout à fait continuer dans Colab, et la
correction ne dépend pas de l'outil.

**La séance 6 se termine par une synthèse du cours** (25 minutes, sur slides,
sans notebook) : le parcours d'un projet en une image, trois grilles de
lecture, et les trois questions test de `examen/README.md` traitées à deux,
puis la présentation de l'énoncé du devoir 3.

Le chapitre 2 gagne par ailleurs une section 2.4 sur le stockage des données,
absente du plan initial : elle porte une habitude professionnelle que le cours
évalue dans chaque devoir.
