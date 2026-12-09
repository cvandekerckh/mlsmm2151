# Tutoriel : exécuter un notebook dans VS Code, avec uv

*MLSMM2151 Data Science · Interlude · Séance 5, mardi 15 décembre, après-midi · 30 minutes*

> **Facultatif.** Colab suffit pour tout le cours. Ce tutoriel prend votre
> devoir 2 comme exemple, mais **vous pouvez tout à fait continuer à faire le
> devoir 2 dans Colab** : la correction ne dépend pas de l'outil, et ce
> tutoriel n'entre dans aucune note.

Jusqu'ici, Colab exécutait vos notebooks. Ce tutoriel montre l'autre façon
de faire, celle du monde professionnel : les exécuter **sur votre
ordinateur**, dans VS Code, ici sur le dépôt de votre devoir 2. Vous y gagnez
deux choses : plus de téléchargement du notebook à chaque séance de travail,
et des paquets dont vous connaissez la version.

Nous le faisons ensemble, juste avant la pause : une installation qui traîne
se termine pendant la pause. Si quelque chose bloque, voyez le
[dépannage](#dépannage), ou levez la main.

## Le principe

Pourquoi ne pas tout installer une fois pour toutes, dans le Python de
l'ordinateur ? Parce que deux projets demandent souvent deux versions
différentes d'un même paquet, et qu'un seul Python ne peut en garder qu'une.

![Sans environnement virtuel, deux projets se disputent la version de NumPy du Python global ; avec un environnement virtuel chacun, chaque projet a la sienne](images/environnements-virtuels.png)

La solution : **un environnement virtuel par projet**, un dossier `.venv`
rangé dans le dossier du projet, avec son propre Python et ses propres
paquets. Ce que vous installez pour le devoir 2 ne dérange aucun autre
projet, et inversement.

**uv** gère cet environnement pour vous. Il lit la liste des paquets du
projet, télécharge le bon Python, crée `.venv` et y installe le tout, en une
commande. Vous ne fabriquez rien à la main.

![Le dossier du dépôt contient les fichiers écrits par uv et le dossier .venv, et le noyau relie le notebook à cet environnement](images/vscode-environnement.png)

Voici ce que vous croiserez dans le dossier, et qui l'écrit :

| | Ce que c'est | Qui l'écrit | Dans le dépôt ? |
|---|---|---|---|
| `pyproject.toml` | **Ce que le projet demande** : la version de Python et les paquets, chacun avec une version *minimale* | L'enseignant : c'est celui du cours, vous le téléchargez (étape 3) | Oui, vous pouvez le commit |
| `uv.lock` | **Ce que uv installe** : la version *exacte* de chaque paquet, y compris ceux que personne n'a demandés | uv, à partir de `pyproject.toml` ; fourni avec lui | Oui, vous pouvez le commit |
| `.venv` | **Le résultat** : un Python et les paquets installés, rien d'autre | uv, automatiquement | Non, git l'ignore |
| uv | **L'outil** qui fait tout cela | Vous l'installez une fois (étape 2) | Non, il est sur votre ordinateur |

La différence entre les deux fichiers se voit sur pandas :

| | Ce qu'on y lit | Ce que cela veut dire |
|---|---|---|
| `pyproject.toml` | `"pandas>=2.0"` | N'importe quel pandas à partir de 2.0 convient |
| `uv.lock` | `name = "pandas"`, `version = "3.1.2"` | Ce jour-là, uv a choisi et installé pandas 3.1.2, exactement |

`pyproject.toml` est court : quelques lignes, les paquets que vous utilisez
vraiment. `uv.lock` est long : pandas a lui-même besoin de `python-dateutil`,
de `tzdata`, etc., et uv note la version exacte de chacun. Pour les dix
paquets du cours, il en compte une soixantaine.

Attention à un piège de lecture : `"optuna>=5.0"` ressemble à une version
exacte, mais le `>=` dit « au moins ». Seul `uv.lock` fige les versions. C'est lui qui garantit que `uv sync`, sur un
autre ordinateur ou dans six mois, réinstalle exactement les mêmes paquets.

Vous n'écrivez donc **rien** de tout cela, et vous n'y touchez pas : votre
seule commande est `uv sync`. Si `.venv` s'abîme, rien n'est perdu :
supprimez le dossier et relancez `uv sync`, uv le refabrique à l'identique.

Pour un nouveau projet, uv sait aussi écrire `pyproject.toml` lui-même, à
partir de rien : vous lui nommez les paquets, il tient la liste et le
`uv.lock`. Ce n'est pas l'objet de ce tutoriel, qui part de la liste du
cours.

Reste le **noyau** : le Python qui exécute les cellules d'un notebook. Vous
direz à VS Code d'utiliser celui de `.venv` (étape 4).

Les étapes 1 et 2 se font une fois par ordinateur, l'étape 3 une fois par
dossier, les étapes 4 et 5 à chaque séance de travail.

---

## 1. Installer VS Code et ses deux extensions

1. Téléchargez VS Code sur [code.visualstudio.com](https://code.visualstudio.com),
   installez-le et ouvrez-le. Il est en anglais, comme les menus cités ici :
   s'il propose d'installer un module de langue française, refusez.
2. Menu `View` > `Extensions` : cherchez et installez **Python**, puis
   **Jupyter**, toutes deux publiées par Microsoft.

## 2. Installer uv

uv crée les environnements, et télécharge Python lui-même. **C'est la seule
étape qui dépend de votre ordinateur.** Dans VS Code, ouvrez un terminal avec
`Terminal` > `New Terminal`, collez-y la ligne de votre système et validez.

Sur Mac (ou Linux) :

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Sur Windows :

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Quand `everything's installed!` s'affiche, **quittez VS Code, toutes fenêtres
fermées, puis rouvrez-le** : un terminal ouvert avant l'installation ne connaît
pas uv. Dans un nouveau terminal, `uv --version` affiche un numéro de version.

## 3. Installer l'environnement du devoir

1. `File` > `Open Folder...` : choisissez **le dossier de votre dépôt du
   devoir 2**, celui que GitHub Desktop a cloné. À la question `Do you trust
   the authors of the files in this folder?`, répondez
   `Yes, I trust the authors`.
2. Téléchargez les deux fichiers du cours, [`pyproject.toml`](https://github.com/cvandekerckh/mlsmm2151/blob/main/pyproject.toml)
   et [`uv.lock`](https://github.com/cvandekerckh/mlsmm2151/blob/main/uv.lock) :
   sur chaque page, bouton `Download raw file` (la flèche vers le bas, en
   haut à droite du fichier).
3. Glissez-les depuis vos téléchargements dans l'explorateur de VS Code, à
   gauche, à la racine du dossier, à côté de `notebook.ipynb`. Leur nom doit
   rester exactement `pyproject.toml` et `uv.lock`.
4. `Terminal` > `New Terminal` : le terminal s'ouvre dans ce dossier. Lancez :

```bash
uv sync
```

uv lit `pyproject.toml` : il y trouve la version de Python demandée (3.12,
celle de Colab) et la liste des paquets. Il télécharge ce Python, crée
`.venv` et y installe exactement les versions notées dans `uv.lock` : pandas,
scikit-learn, mais aussi xgboost et optuna, et `ipykernel`, la pièce qui
permet à VS Code d'exécuter un notebook. Tout ce dont le devoir 2 a besoin y
est déjà.

Comptez une ou deux minutes sur une bonne connexion. `.venv` apparaît dans
l'explorateur, à gauche ; il n'entre pas dans votre dépôt, le `.gitignore`
du devoir l'écarte déjà.

Le `requirements.txt` de votre dépôt ne sert plus : `pyproject.toml` le
remplace. Supprimez-le (clic droit dans l'explorateur, `Delete`), pour ne pas
garder deux listes.

## 4. Ouvrir le notebook et choisir le noyau

1. Dans l'explorateur de fichiers de VS Code, à gauche, cliquez sur
   `notebook.ipynb`.
2. En haut à droite du notebook, cliquez sur `Select Kernel`, puis
   `Python Environments...`, puis l'entrée **`.venv`**. Si `.venv` y est déjà
   affiché, il n'y a rien à choisir.
3. Exécutez une cellule avec `Maj` + `Entrée` (les mêmes touches sur Windows et
   sur Mac), ou tout le notebook avec `Run All`, au-dessus du notebook.

La cellule de préparation télécharge les données, comme dans Colab, dans un
dossier `.donnees_mlsmm2151` que git ignore.

## 5. Enregistrer, commit, push

Le notebook que vous modifiez **est** celui de votre dépôt : plus rien à
télécharger. Dans VS Code, `File` > `Save` ; puis dans GitHub Desktop,
`Summary`, `Commit to main`, `Push origin`.

Dans la liste `Changes` de GitHub Desktop :

- `pyproject.toml`, `uv.lock`, et la suppression de `requirements.txt` :
  cochez-les. Ils ne gênent ni Colab ni la correction, et permettent de
  recréer votre environnement à l'identique sur un autre ordinateur, avec
  `uv sync`.
- `donnees.py` : **ne le cochez pas**. Le notebook l'a téléchargé pour charger
  les données.

Avant de remettre : `Restart`, `Run All`, puis `File` > `Save`.

**Passer de Colab à VS Code, et retour.** Les deux travaillent sur le même
dépôt. Avant de changer d'outil, poussez ce que vous avez fait ; en arrivant
dans l'autre, récupérez-le (`Pull origin` dans GitHub Desktop, ou une
nouvelle ouverture depuis GitHub dans Colab).

---

## Vérification : êtes-vous prêt ?

- [ ] `uv --version` affiche un numéro de version dans le terminal de VS Code.
- [ ] L'explorateur de VS Code montre `pyproject.toml`, `uv.lock` et un dossier `.venv` dans mon dépôt.
- [ ] Le notebook affiche `.venv` en haut à droite.
- [ ] La cellule de préparation affiche les premières lignes des données.

**La suite** : rien d'obligatoire. Avancez le devoir 2 dans l'outil qui vous
convient, VS Code ou Colab.

## Et les notebooks du cours ?

Le dépôt du cours est déjà un projet uv : `pyproject.toml` et `uv.lock` y
sont fournis. Une seule commande suffit donc.

1. Dans GitHub Desktop, `File` > `Clone repository...`, onglet `URL` :
   collez `cvandekerckh/mlsmm2151`.
2. Ouvrez ce dossier dans VS Code, un nouveau terminal, puis :

```bash
uv sync
```

uv lit `uv.lock`, crée `.venv` et installe exactement les versions prévues,
xgboost et optuna compris. Travaillez sur une **copie** de chaque notebook,
pour que `Pull origin` continue de récupérer les nouveaux chapitres ; après un
`Pull origin`, relancez `uv sync`, au cas où la liste aurait changé.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `uv` n'est pas reconnu, ou `command not found: uv` | Le terminal a été ouvert avant l'installation de uv | Quittez VS Code, toutes fenêtres fermées, et rouvrez-le |
| Sur Windows, un message rouge cite `Activate.ps1` et `running scripts is disabled on this system` | VS Code essaie d'activer `.venv` dans le terminal, PowerShell bloque les scripts | Sans conséquence : uv trouve `.venv` sans l'activer. Continuez |
| ``No `pyproject.toml` found`` | Le terminal n'est pas dans le dossier du dépôt, ou le fichier n'y est pas, ou il a été renommé au téléchargement (`pyproject (1).toml`, `pyproject.toml.txt`) | `File` > `Open Folder...` sur le dossier du dépôt ; vérifiez que `pyproject.toml` et `uv.lock` sont à la racine, avec ces noms exacts ; un nouveau terminal, puis `uv sync` |
| Un avertissement jaune `VIRTUAL_ENV=... does not match the project environment path .venv` | Un autre environnement (conda, par exemple) est actif dans le terminal | Sans conséquence : uv l'ignore et installe dans `.venv`. Continuez |
| `Python Environments...` ou `.venv` manque dans la liste des noyaux | L'extension Python manque, ou vous avez ouvert le fichier seul et non le dossier | Vérifiez l'étape 1, puis `File` > `Open Folder...`, puis quittez et rouvrez VS Code |
| Un bandeau `Restricted Mode`, et les cellules ne s'exécutent pas | Vous n'avez pas répondu `Yes, I trust the authors` | Dans le bandeau : `Manage`, puis `Trust` |
| `No module named 'pandas'`, ou VS Code demande d'installer `ipykernel` | Le notebook tourne avec un autre Python que `.venv` | Cliquez sur le nom du noyau, en haut à droite, et choisissez `.venv` |
| `No module named 'optuna'` (ou un autre paquet du cours) | `uv sync` n'a pas été lancé, ou le noyau n'est pas `.venv` | `uv sync` dans le terminal, vérifiez le noyau, puis `Restart` du notebook |
| `import xgboost` échoue | Il lui manque une bibliothèque du système, que uv n'installe pas (`libomp` sur Mac) | Exécutez ce notebook-là dans Colab |
