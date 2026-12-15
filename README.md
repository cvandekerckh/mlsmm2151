# MLSMM2151 : Data Science

> **Applied Data Science with Python** · Louvain School of Management, UCLouvain

Cours d'introduction à la Data Science appliquée avec Python, structuré autour
d'un **projet fil rouge** unique. C'est la suite naturelle du cours
[Data Analytics (MLSMM2116)](https://uclouvain.be/cours-2026-MLSMM2116), en version appliquée : la théorie y a été posée,
ici on la met en pratique, en code, sur des données réelles. Six séances de trois heures, entièrement
pratiques : le matériel est constitué de notebooks que vous ouvrez en un clic
dans Google Colab, et trois devoirs se rendent via GitHub.

Enseignant : Corentin Vande Kerckhove · `corentin.vandekerckhove[at]uclouvain.be`

---

## 🎯 Objectifs

À l'issue de ce cours, vous serez capable de :

- maîtriser l'écosystème Python du Data Scientist (Pandas, Matplotlib,
  Scikit-Learn) ;
- préparer, nettoyer et transformer des **données réelles**, avec tout ce
  qu'elles ont de désordonné ;
- construire, évaluer et comparer des modèles d'apprentissage supervisé et non
  supervisé ;
- **choisir et défendre** une méthodologie, plutôt que d'appliquer une recette ;
- interpréter des résultats de manière critique, et en reconnaître les limites ;
- appliquer les bonnes pratiques de reproductibilité d'un projet de data science.

---

## 📚 Table des matières

- [Calendrier](#-calendrier) : le planning de la majeure, et toutes les dates de ce cours
- [Organisation du dépôt](#-organisation-du-dépôt) : où trouver quoi
- [Prérequis](#-prérequis) : ce qu'il faut avant la première séance
- [Les données](#-les-données) : le fil rouge, et pourquoi rien n'est stocké ici
- [Évaluation](#-évaluation) : devoirs et examen
- [Notes collectives](#-notes-collectives) : les pads de prise de notes, et votre dossier `students/`
- [Utilisation des IA](#-utilisation-des-ia) : ce qui est permis, et à quelles conditions
- [Licence](#-licence)

Le plan détaillé du cours, section par section, est dans [`plan.md`](plan.md).

---

## 🗂️ Organisation du dépôt

Deux notions différentes, à ne pas confondre :

- les **chapitres** structurent la matière. Un chapitre = un dossier dans
  [`chapitres/`](chapitres/) = une unité de contenu cohérente ;
- les **séances** structurent le temps. Une séance = trois heures = un ou
  plusieurs chapitres.

Le calendrier ci-dessous fait le lien entre les deux. Si vous cherchez un sujet,
passez par les chapitres. Si vous cherchez ce qu'on fait mardi, passez par le
calendrier.

```
mlsmm2151/
├── chapitres/          La matière. Un dossier par chapitre, avec ses notebooks
│   └── chNN-.../
│       ├── README.md   Objectifs, séance de rattachement, durée, liens Colab
│       ├── 01-....ipynb
│       └── corriges/   Corrigés des hack-times, publiés après la séance
├── devoirs/            Énoncés, grilles de correction, squelettes des dépôts de devoir
├── data/               Codebooks et provenance. AUCUNE donnée, voir plus bas
├── examen/             Format de l'examen et matière concernée
├── students/           Votre espace : notes collectives, exercices, à vous de l'organiser
├── utils/              Code partagé, dont le chargement des données
├── plan.md             Le plan détaillé, chapitre par chapitre
├── CONTRIBUTING.md     Comment publier dans students/
├── pyproject.toml      Les paquets du cours, avec uv.lock : `uv sync` (voir tutoriel-vscode.md)
└── README.md
```

---

## 📅 Calendrier

### Calendrier général de la majeure

Ce cours est l'un des trois de la majeure Business Analytics. Voici le planning
effectif du quadrimestre, avec les deux autres cours, en deux moitiés
([version complète](images/planning-majeure-2026-q1.png)).

**Du 13 novembre au 1er décembre**

![Planning de la majeure, du 13 novembre au 1er décembre](images/planning-majeure-2026-q1-a.png)

**Du 4 au 18 décembre**

![Planning de la majeure, du 4 au 18 décembre](images/planning-majeure-2026-q1-b.png)

### Calendrier spécifique de ce cours

Une séance pleine compte 150 minutes de cours, théorie sur slides et notebooks ; les 30 minutes restantes vont à
l'ouverture, à la pause et à la clôture. La séance 1 en a compté 75 : le reste
est allé à l'inscription et à la mise en route de Colab. La séance 3 en compte
125, le reste allant au lancement du devoir 2. Les séances sont interactives : chaque
notebook alterne explication, démonstration et **hack-time**, cinq à dix
minutes pour modifier du code et regarder ce qui change. Venez avec un
ordinateur.

| Date | Quoi |
|---|---|
| ven 13/11, 9h45 | **Séance 1** : [Ch1 Le projet fil rouge](chapitres/ch01-projet-fil-rouge/) · [Ch2 Reproductibilité](chapitres/ch02-reproductibilite-git/), notebook 1 |
| ven 27/11, 9h45 | **Séance 2** : [Ch2 Git et GitHub](chapitres/ch02-reproductibilite-git/), notebook 2 · [Ch3 Exploration et nettoyage](chapitres/ch03-exploration-nettoyage/) |
| ven 27/11, en séance | **Lancement du devoir** : [D1 Exploration et nettoyage](devoirs/devoir-1-preparation/), en deux temps : le [tutoriel](devoirs/devoir-1-preparation/tutoriel.md) après le chapitre 2, puis 50 minutes pour démarrer le notebook du devoir après le chapitre 3 |
| mar 01/12, 13h45 | **Séance 3** : [Ch4 Fondements du supervisé et validation](chapitres/ch04-fondements-validation/) · [Ch5 Évaluation des modèles](chapitres/ch05-evaluation-modeles/) |
| mar 01/12, 13h45 | **Lancement du devoir** : [D2 Modélisation supervisée](devoirs/devoir-2-supervise/) |
| dim 13/12, 23h59 | **Remise du devoir** : [D1 Exploration et nettoyage](devoirs/devoir-1-preparation/) |
| mar 15/12, 9h45 | **Séance 4** : [Ch6 Modèles supervisés](chapitres/ch06-modeles-supervises/) |
| mar 15/12, 13h45 | **Séance 5** : [Ch7 Feature engineering et feature selection](chapitres/ch07-feature-engineering-selection/) · interlude facultatif [Travailler sur sa machine, avec VS Code et uv](tutoriel-vscode.md), juste avant la pause · [Ch8 Pipeline complet et hyperparamètres](chapitres/ch08-pipeline-hyperparametres/) |
| ven 18/12, 9h45 | **Séance 6** : [Ch9 Clustering et segmentation](chapitres/ch09-clustering/) · [Ch10 Réduction de dimension](chapitres/ch10-reduction-dimension/) · synthèse du cours et préparation de l'examen (25 min, [slides](slides/)) |
| ven 18/12, en fin de séance | **Lancement du devoir** : [D3 Apprentissage non supervisé](devoirs/devoir-3-non-supervise/), présentation de l'énoncé (10 min) |
| lun 04/01, 23h59 | **Remise du devoir** : [D2 Modélisation supervisée](devoirs/devoir-2-supervise/) |
| dim 10/01, 23h59 | **Remise du devoir** : [D3 Apprentissage non supervisé](devoirs/devoir-3-non-supervise/) |
| *date à venir* | **Examen** : voir [`examen/`](examen/) |

Le README de chaque chapitre donne ses objectifs, sa durée et les liens Colab de
ses notebooks. Le plan détaillé, section par section, est dans
[`plan.md`](plan.md).

---

## 🛠️ Prérequis

- **Le cours [Data Analytics (MLSMM2116)](https://uclouvain.be/cours-2026-MLSMM2116)**, ou l'équivalent.
- **Des bases en Python.** Variables, listes, boucles, fonctions.
- **Un compte Google**, pour utiliser Colab. Rien à installer sur votre machine.
- **Un compte GitHub**, pour rendre les devoirs, et **GitHub Desktop** sur votre
  machine, installé en séance 2. Créez le compte avant la séance 1 :
  [github.com/signup](https://github.com/signup).

**Avant la séance 1, suivez le guide [`premiers-pas.md`](premiers-pas.md).** Il
contient tout : la création du compte GitHub, le formulaire d'inscription qui
relie votre pseudo à votre nom, les invitations à accepter, l'autorisation de
Colab et votre premier commit, avec une table de dépannage.

---

## 💾 Les données

**Aucune donnée n'est stockée dans ce dépôt, et c'est volontaire.** Les notebooks
téléchargent ce dont ils ont besoin. Votre travail personnel va dans votre Google
Drive ou votre OneDrive UCLouvain, jamais dans un dépôt git.

C'est une habitude professionnelle que le cours enseigne, pratique, et évalue
dans les devoirs. Le pourquoi et le comment sont dans
[`data/README.md`](data/README.md), et le chapitre 2 vous les fait appliquer.

Le fil rouge est un jeu de données **Airbnb Bruxelles** (Inside Airbnb,
CC BY 4.0), utilisé du premier au dernier chapitre, avec deux questions métier :
prédire le prix d'une annonce (régression) et repérer les profils Superhost
(classification).

---

## ✅ Évaluation

| Part | Quoi |
|---|---|
| **50 %** | Trois devoirs de programmation, rendus dans un dépôt GitHub privé |
| **50 %** | Examen en session, entièrement sous forme de QCM |

> **Pas de seconde session.** Le cours est en évaluation continue : la moitié
> de la note vient des devoirs remis pendant le quadrimestre. Il n'y a donc
> **aucune possibilité d'améliorer la note du cours ensuite**, et aucune
> seconde session n'est organisée.

Les devoirs :

| Devoir | Matière | Publié | Dû | Poids |
|---|---|---|---|---|
| [D1 Exploration et nettoyage](devoirs/devoir-1-preparation/) | Ch2 et Ch3 | 27/11 | **13/12** | 15 % |
| [D2 Modélisation supervisée](devoirs/devoir-2-supervise/) | Ch4 à Ch8 | 01/12 | **04/01** | 25 % |
| [D3 Apprentissage non supervisé](devoirs/devoir-3-non-supervise/) | Ch9 et Ch10 | 18/12 | **10/01** | 10 % |

Les devoirs ne sont pas évalués sur le seul fait que le code tourne. La qualité
des choix méthodologiques, la clarté des explications, la reproductibilité et la
réflexion critique comptent autant. Les règles communes, les grilles de
correction et les garde-fous sur l'usage de l'IA sont dans
[`devoirs/README.md`](devoirs/README.md).

Le format de l'examen et la matière concernée sont dans
[`examen/README.md`](examen/README.md).

---

## 📝 Notes collectives

Chaque séance a son pad de prise de notes partagée, sur
[Framapad](https://framapad.org). Un étudiant est responsable du pad de la
séance : il le crée, en communique le lien aux autres, puis le restructure après
la séance et le publie dans [`students/`](students/) via une pull request,
relue par un autre étudiant. Tout le monde peut compléter : liens évoqués,
questions posées, commandes utiles, points restés obscurs.

Les pads de cette année :

- **Séance 1** (ven 13/11) : https://mensuel.framapad.org/p/3d1ffi6mcy-aomx?lang=fr
- **Séance 2** (ven 27/11) : https://mensuel.framapad.org/p/9pdq9tko4a-aow9?lang=fr

Le dossier `students/` est le seul que vous pouvez modifier dans ce dépôt, et
vous l'organisez comme vous voulez : notes, exercices, scripts à partager. Le
fonctionnement est décrit dans [`CONTRIBUTING.md`](CONTRIBUTING.md).

Il n'y a pas de groupe de discussion pour ce cours. Les questions se posent en
séance, où la réponse profite à tous, ou par e-mail à l'enseignant.

---

## 🤖 Utilisation des IA

Certaines parties de ce matériel pédagogique ont été rédigées avec l'assistance
d'outils d'intelligence artificielle, selon un guide de style et de contenu
fixé par l'enseignant. L'ensemble des programmes, des explications et des
exercices reste sous sa responsabilité : il a validé chaque étape et vérifié que
chaque notebook s'exécute.

Votre propre usage de ces outils dans les devoirs est encadré, pas interdit :
les règles sont dans [`devoirs/README.md`](devoirs/README.md). La règle
principale est la transparence, et le fait que vous devez pouvoir expliquer et
défendre tout ce que vous rendez.

---

## 📄 Licence

Le contenu de ce dépôt est publié sous licence
[CC BY-NC-SA 4.0](LICENSE) : vous pouvez le réutiliser et l'adapter, à condition
de citer la source, sans usage commercial, et en partageant dans les mêmes
conditions.

Les données Airbnb proviennent d'[Inside Airbnb](https://insideairbnb.com) et
sont sous licence CC BY 4.0.
