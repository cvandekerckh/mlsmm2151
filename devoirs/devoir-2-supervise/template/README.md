# Devoir 2 : Modélisation supervisée

**MLSMM2151 Data Science** · chapitres 4 à 8 · 25 % de la note finale

## ⏰ Échéance : lundi 4 janvier, 23h59

Ce qui est dans ce dépôt à cette heure-là constitue votre rendu. **Il n'y a pas
de bouton « rendre ».**

---

## Par où commencer

1. Ouvrez `notebook.ipynb` dans Google Colab :
   `Fichier` > `Ouvrir un notebook` > onglet `GitHub` > ce dépôt.
2. Renseignez votre nom et votre **matricule** dans la première cellule.
3. Lisez [l'énoncé complet](https://github.com/cvandekerckh/mlsmm2151/blob/main/devoirs/devoir-2-supervise/enonce.md).
4. Faites les parties 1 et 2 dès le 1er décembre, les parties 3 à 5 après le
   15 décembre, et **poussez vos commits au fur et à mesure**.

## Ce que contient ce dépôt

| Fichier | À quoi il sert |
|---|---|
| `notebook.ipynb` | Le squelette à compléter. C'est votre rendu principal |
| `REFLEXION.md` | **Obligatoire.** Sans lui, le devoir n'est pas corrigé |
| `sujet.py` | Tire votre variante individuelle. Ne le modifiez pas |
| `pyproject.toml`, `uv.lock` | Les bibliothèques nécessaires, pour travailler sur votre machine avec uv (`uv sync`). Inutiles dans Colab |
| `.gitignore` | Empêche de commiter des données. Ne le modifiez pas |

## Les trois erreurs qui coûtent le plus de points

1. **Le notebook ne s'exécute pas de bout en bout.** Il est corrigé en le
   clonant sur une machine vierge et en lançant `Redémarrer et tout exécuter`.
   Vérifiez avant de rendre, cela prend deux minutes.
2. **`REFLEXION.md` est vide.** Le devoir n'est alors pas corrigé du tout.
3. **Un seul commit la veille.** L'historique fait partie de l'évaluation :
   cinq commits minimum, répartis dans le temps.

## Checklist

- [ ] `Redémarrer et tout exécuter` : aucune erreur
- [ ] Nom, prénom et matricule renseignés
- [ ] `git status` ne montre aucun `.csv`
- [ ] `REFLEXION.md` rempli, déclaration d'IA comprise
- [ ] Au moins cinq commits, étalés
- [ ] Chaque section contient une analyse rédigée

---

[Énoncé](https://github.com/cvandekerckh/mlsmm2151/blob/main/devoirs/devoir-2-supervise/enonce.md) ·
[Grille de correction](https://github.com/cvandekerckh/mlsmm2151/blob/main/devoirs/devoir-2-supervise/grille.md) ·
[Règles communes](https://github.com/cvandekerckh/mlsmm2151/blob/main/devoirs/README.md)
