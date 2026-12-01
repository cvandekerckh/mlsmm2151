# Tutoriel : exécuter un notebook dans VS Code, avec uv

*MLSMM2151 Data Science · Chapitre 9 · Séance 5, mardi 15 décembre, après-midi · 35 minutes*

Colab reste utilisable jusqu'à la fin du cours. Ce tutoriel installe une
alternative, que nous mettons en place ensemble en séance : exécuter les notebooks **sur votre ordinateur**, dans VS Code. Vous y gagnez
trois choses : plus de téléchargement du notebook à chaque séance de travail,
un notebook qui s'ouvre sans connexion, et des paquets dont vous connaissez la
version.

Deux outils :

- **VS Code** : l'éditeur, qui affiche et exécute les notebooks ;
- **uv** : un outil qui installe Python et les paquets (pandas, scikit-learn)
  dans un dossier `.venv`, à l'intérieur de votre projet. Rien n'est installé
  ailleurs sur votre ordinateur, et vous n'avez pas besoin d'avoir déjà Python.

Les étapes 1 et 2 se font une fois par ordinateur, l'étape 3 une fois par
dossier, les étapes 4 et 5 à chaque séance de travail.

---

## 1. Installer VS Code et ses deux extensions

1. Téléchargez VS Code sur [code.visualstudio.com](https://code.visualstudio.com)
   et installez-le.
2. Ouvrez VS Code, puis le panneau des extensions (l'icône aux quatre carrés,
   à gauche).
3. Cherchez et installez **Python**, puis **Jupyter**, toutes deux éditées par
   Microsoft.

## 2. Installer uv

Ouvrez un terminal dans VS Code : `Terminal` > `New Terminal`. Collez la ligne
qui correspond à votre système, puis validez.

**macOS ou Linux**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Fermez VS Code et rouvrez-le** : c'est ce qui lui fait découvrir uv. Vérifiez
ensuite, dans un nouveau terminal :

```bash
uv --version
```

Un numéro de version s'affiche : uv est installé.

## 3. Préparer le dossier

1. Dans VS Code : `File` > `Open Folder...`, et choisissez **le dossier de votre
   dépôt de devoir**, celui que GitHub Desktop a cloné. Il contient
   `notebook.ipynb` et `requirements.txt`.
2. Ouvrez un terminal (`Terminal` > `New Terminal`). Il s'ouvre dans ce dossier.
3. Créez l'environnement, puis installez-y les paquets :

```bash
uv venv --python 3.12
uv pip install --python .venv -r requirements.txt ipykernel
```

La première ligne crée le dossier `.venv` avec Python 3.12, que uv télécharge
s'il n'est pas sur votre ordinateur. La seconde y installe les paquets listés
dans `requirements.txt`, plus `ipykernel`, la pièce qui permet à VS Code
d'exécuter un notebook avec cet environnement.

Le dossier `.venv` n'entre pas dans votre dépôt : le fichier `.gitignore` du
devoir l'écarte déjà. S'il vous manque un paquet plus tard, ajoutez-le de la
même façon : `uv pip install --python .venv nom-du-paquet`.

## 4. Ouvrir le notebook et choisir le noyau

1. Dans l'explorateur de fichiers de VS Code, à gauche, cliquez sur
   `notebook.ipynb`.
2. En haut à droite du notebook, cliquez sur `Select Kernel`, puis
   `Python Environments...`, puis l'entrée **`.venv`**.
3. Exécutez une cellule avec `Maj` + `Entrée`, ou tout le notebook avec
   `Run All`.

Le **noyau** est le Python qui exécute vos cellules. Tant que `.venv` est
affiché en haut à droite, ce sont bien les paquets de l'étape 3 qui servent.

La cellule de préparation télécharge les données, comme dans Colab. Elles
arrivent dans un dossier `.donnees_mlsmm2151`, que git ignore : le premier
chargement prend quelques secondes, les suivants sont immédiats.

## 5. Enregistrer, commit, push

Le notebook que vous modifiez **est** celui de votre dépôt. Il n'y a donc plus
rien à télécharger :

```
1. VS Code : travailler, puis enregistrer (Ctrl + S, ou Cmd + S)
2. GitHub Desktop : Summary, Commit to main, Push origin
```

Dans la liste `Changes` de GitHub Desktop, un fichier `donnees.py` apparaît :
c'est le code de chargement des données, que le notebook télécharge. **Ne le
cochez pas.** Seuls `notebook.ipynb` et `REFLEXION.md` font partie de votre
rendu.

Avant de remettre : `Restart` puis `Run All`, pour vérifier que le notebook
s'exécute de haut en bas, puis enregistrez.

---

## Et les notebooks du cours ?

La marche est la même, dans un autre dossier :

1. Dans GitHub Desktop : `File` > `Clone repository...`, onglet `URL`, et
   collez `cvandekerckh/mlsmm2151`.
2. Ouvrez ce dossier dans VS Code et refaites l'étape 3 : le dépôt du cours a
   lui aussi son `requirements.txt`.
3. **Travaillez sur une copie** du notebook : clic droit sur le fichier,
   `Copy`, puis `Paste`. L'original reste intact, et `Pull origin` continue de
   récupérer les nouveaux chapitres sans conflit.

Dans ce dépôt, vous ne faites ni commit ni push en dehors de `students/`.

---

## Vérification : êtes-vous prêt ?

- [ ] `uv --version` affiche un numéro de version dans le terminal de VS Code.
- [ ] Le dossier de mon dépôt contient un dossier `.venv`.
- [ ] Le notebook affiche `.venv` en haut à droite.
- [ ] La cellule de préparation s'exécute et affiche les premières lignes des
      données.

---

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `uv` n'est pas reconnu comme commande | VS Code était ouvert pendant l'installation | Fermez complètement VS Code et rouvrez-le |
| `.venv` n'apparaît pas dans la liste des noyaux | VS Code n'a pas encore vu le nouveau dossier, ou vous avez ouvert le fichier seul et non le dossier | `File` > `Open Folder...` sur le dossier du dépôt, puis `Ctrl` + `Maj` + `P` (ou `Cmd` + `Maj` + `P`) et `Developer: Reload Window` |
| VS Code propose d'installer `ipykernel` et échoue | `ipykernel` n'est pas dans `.venv` | Relancez la seconde commande de l'étape 3 |
| `ModuleNotFoundError: No module named 'pandas'` | Le notebook tourne avec un autre Python que `.venv` | Regardez le noyau en haut à droite et choisissez `.venv` |
| Les paquets s'installent ailleurs que dans `.venv` | Un autre environnement (conda, par exemple) est actif dans le terminal | Gardez bien `--python .venv` dans la commande : il force la destination |
| Un fichier `.csv` apparaît dans `Changes` | Des données ont été enregistrées dans le dossier | Ne le cochez pas, et supprimez-le : aucune donnée n'entre dans le dépôt |
| Le notebook ne s'exécute plus dans Colab | Rien à voir avec VS Code : les deux lisent le même fichier `.ipynb` | Importez-le dans Colab comme d'habitude, vous pouvez passer de l'un à l'autre |
