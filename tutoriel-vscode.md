# Tutoriel : exécuter un notebook dans VS Code, avec uv

*MLSMM2151 Data Science · Interlude · Séance 5, mardi 15 décembre, après-midi · 30 minutes*

Jusqu'ici, Colab exécutait votre notebook. Ce tutoriel installe l'autre façon
de faire : l'exécuter **sur votre ordinateur**, dans VS Code, sur le dépôt de
votre devoir 2. Vous y gagnez deux choses : plus de téléchargement du notebook
à chaque séance de travail, et des paquets dont vous connaissez la version.
Colab reste utilisable jusqu'à la fin du cours.

Nous le faisons ensemble, juste avant la pause : une installation qui traîne
se termine pendant la pause. Si quelque chose bloque, voyez le
[dépannage](#dépannage), ou levez la main.

## Le principe

![Le dossier du dépôt contient un dossier .venv, et le noyau relie le notebook à cet environnement](images/vscode-environnement.png)

Un **environnement virtuel** est un dossier, `.venv`, rangé dans le dossier de
votre projet : il contient un Python et les paquets de ce projet, rien d'autre.
On en crée **un par projet**, pour que chacun garde ses propres versions : ce
que vous installez pour le devoir 2 ne dérange aucun autre projet, et un
environnement abîmé se supprime puis se recrée à partir de `requirements.txt`.
Le **noyau** est le Python qui exécute vos cellules : ce sera celui de `.venv`.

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

## 3. Créer l'environnement du projet

1. `File` > `Open Folder...` : choisissez **le dossier de votre dépôt du
   devoir 2**, celui que GitHub Desktop a cloné. À la question `Do you trust
   the authors of the files in this folder?`, répondez
   `Yes, I trust the authors`.
2. `Terminal` > `New Terminal` : le terminal s'ouvre dans ce dossier.
3. Lancez ces deux commandes, l'une après l'autre :

```bash
uv venv --python 3.12
```

```bash
uv pip install --python .venv -r requirements.txt ipykernel
```

La première crée `.venv` avec Python 3.12. La seconde y installe les paquets de
`requirements.txt`, plus `ipykernel`, la pièce qui permet à VS Code d'exécuter
un notebook avec cet environnement. `--python .venv` désigne la destination,
même si un autre environnement (conda, par exemple) est actif dans le terminal.

Comptez moins d'une minute sur une bonne connexion. `.venv` n'entre pas dans
votre dépôt : le `.gitignore` du devoir l'écarte déjà.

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

Dans la liste `Changes`, un fichier `donnees.py` apparaît : le notebook l'a
téléchargé pour charger les données. **Ne le cochez pas.** Avant de remettre :
`Restart`, `Run All`, puis `File` > `Save`.

---

## Vérification : êtes-vous prêt ?

- [ ] `uv --version` affiche un numéro de version dans le terminal de VS Code.
- [ ] L'explorateur de VS Code montre un dossier `.venv` dans mon dépôt.
- [ ] Le notebook affiche `.venv` en haut à droite.
- [ ] La cellule de préparation affiche les premières lignes des données.

**La suite** : avancez le devoir 2 dans cet environnement, en dehors de la
séance.

## Et les notebooks du cours ?

Même marche, dans un autre dossier, donc avec **son propre environnement** :
clonez `cvandekerckh/mlsmm2151` avec GitHub Desktop (`File` >
`Clone repository...`, onglet `URL`), ouvrez ce dossier dans VS Code et refaites
l'étape 3. Son `requirements.txt`, à la racine, contient aussi xgboost.
Travaillez sur une **copie** de chaque notebook, pour que `Pull origin` continue
de récupérer les nouveaux chapitres.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `uv` n'est pas reconnu, ou `command not found: uv` | Le terminal a été ouvert avant l'installation de uv | Quittez VS Code, toutes fenêtres fermées, et rouvrez-le |
| Sur Windows, un message rouge cite `Activate.ps1` et `running scripts is disabled on this system` | VS Code essaie d'activer `.venv` dans le terminal, PowerShell bloque les scripts | Sans conséquence : `--python .venv` désigne l'environnement sans l'activer. Continuez |
| `File not found: requirements.txt`, ou `No virtual environment found` | Le terminal n'est pas dans le dossier du dépôt, ou la première commande n'y a pas été lancée | `File` > `Open Folder...` sur le dossier du dépôt, un nouveau terminal, puis les deux commandes |
| `A virtual environment already exists at: .venv` | Vous avez relancé la première commande | Rien à faire : passez à la seconde |
| `Python Environments...` ou `.venv` manque dans la liste des noyaux | L'extension Python manque, ou vous avez ouvert le fichier seul et non le dossier | Vérifiez l'étape 1, puis `File` > `Open Folder...`, puis quittez et rouvrez VS Code |
| Un bandeau `Restricted Mode`, et les cellules ne s'exécutent pas | Vous n'avez pas répondu `Yes, I trust the authors` | Dans le bandeau : `Manage`, puis `Trust` |
| `No module named 'pandas'`, ou VS Code demande d'installer `ipykernel` | Le notebook tourne avec un autre Python que `.venv` | Cliquez sur le nom du noyau, en haut à droite, et choisissez `.venv` |
| Notebooks du cours : `import xgboost` échoue | Il lui manque une bibliothèque du système, que uv n'installe pas (`libomp` sur Mac) | Exécutez ce notebook-là dans Colab |
