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

**uv** gère cet environnement pour vous. Vous lui dites quels paquets le
projet utilise ; il écrit la liste, choisit les versions, crée `.venv` et
l'installe. Vous ne fabriquez rien à la main.

![Le dossier du dépôt contient les fichiers écrits par uv et le dossier .venv, et le noyau relie le notebook à cet environnement](images/vscode-environnement.png)

Voici ce que vous croiserez dans le dossier, et qui l'écrit :

| | Ce que c'est | Qui l'écrit | Dans le dépôt ? |
|---|---|---|---|
| `requirements.txt` | La liste des paquets, au format simple que lisent pip et Colab | L'enseignant, déjà fait | Oui, déjà là |
| `pyproject.toml` | **La liste du projet, pour uv** : les paquets et la version de Python | uv, avec `uv init` puis `uv add` (étape 3) | Oui, vous pouvez le commit |
| `uv.lock` | **Les versions exactes** retenues pour chaque paquet, pour réinstaller à l'identique | uv, automatiquement | Oui, vous pouvez le commit |
| `.venv` | **Le résultat** : un Python et les paquets installés, rien d'autre | uv, automatiquement | Non, git l'ignore |
| uv | **L'outil** qui fait tout cela | Vous l'installez une fois (étape 2) | Non, il est sur votre ordinateur |

Vous n'écrivez donc **jamais** `.venv`, `uv.lock` ni `pyproject.toml`
vous-même, et vous n'y touchez pas. Votre rôle se limite à donner des ordres à
uv : `uv add pandas` ajoute pandas à la liste, fixe sa version et l'installe,
en une commande. Si `.venv` s'abîme, rien n'est perdu : supprimez le dossier
et lancez `uv sync`, uv le refabrique à l'identique à partir de `uv.lock`.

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

## 3. Faire du dépôt un projet uv

1. `File` > `Open Folder...` : choisissez **le dossier de votre dépôt du
   devoir 2**, celui que GitHub Desktop a cloné. À la question `Do you trust
   the authors of the files in this folder?`, répondez
   `Yes, I trust the authors`.
2. `Terminal` > `New Terminal` : le terminal s'ouvre dans ce dossier.
3. Lancez ces deux commandes, l'une après l'autre :

```bash
uv init --bare --python 3.12 --pin-python
```

```bash
uv add -r requirements.txt ipykernel
```

La première fait du dossier un projet uv : elle écrit `pyproject.toml`, une
liste encore vide, et `.python-version`, qui retient Python 3.12, celui de
Colab. La seconde remplit la liste avec les paquets de `requirements.txt`,
plus `ipykernel`, la pièce qui permet à VS Code d'exécuter un notebook. Dans
la foulée, uv télécharge Python 3.12, choisit les versions, les note dans
`uv.lock`, crée `.venv` et y installe le tout.

Comptez une ou deux minutes sur une bonne connexion. Les nouveaux fichiers
apparaissent dans l'explorateur de VS Code, à gauche. `.venv` n'entre pas
dans votre dépôt : le `.gitignore` du devoir l'écarte déjà.

**Plus tard, s'il vous manque un paquet** (au chapitre 8, `optuna`), une
seule commande suffit : `uv add optuna`. Ajoutez aussi la ligne `optuna` à
`requirements.txt`, pour que Colab et la correction l'installent eux aussi.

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

- `pyproject.toml`, `.python-version` et `uv.lock` : cochez-les, ils ne gênent
  ni Colab ni la correction, et permettent de recréer votre environnement à
  l'identique sur un autre ordinateur, avec `uv sync`.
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
| `File not found: requirements.txt`, ou `No pyproject.toml found` | Le terminal n'est pas dans le dossier du dépôt, ou `uv init` n'y a pas été lancé | `File` > `Open Folder...` sur le dossier du dépôt, un nouveau terminal, puis les deux commandes |
| `Project is already initialized` | Vous avez relancé `uv init` | Rien à faire : passez à `uv add` |
| `Python Environments...` ou `.venv` manque dans la liste des noyaux | L'extension Python manque, ou vous avez ouvert le fichier seul et non le dossier | Vérifiez l'étape 1, puis `File` > `Open Folder...`, puis quittez et rouvrez VS Code |
| Un bandeau `Restricted Mode`, et les cellules ne s'exécutent pas | Vous n'avez pas répondu `Yes, I trust the authors` | Dans le bandeau : `Manage`, puis `Trust` |
| `No module named 'pandas'`, ou VS Code demande d'installer `ipykernel` | Le notebook tourne avec un autre Python que `.venv` | Cliquez sur le nom du noyau, en haut à droite, et choisissez `.venv` |
| `No module named 'optuna'` (ou un autre paquet) | Le paquet n'est pas dans la liste du projet | `uv add optuna` dans le terminal, puis `Restart` du notebook |
| Notebooks du cours : `import xgboost` échoue | Il lui manque une bibliothèque du système, que uv n'installe pas (`libomp` sur Mac) | Exécutez ce notebook-là dans Colab |
