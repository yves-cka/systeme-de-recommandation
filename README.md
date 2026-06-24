# MyMovies — Système de recommandation de films (Projet NF06, UTT)

Projet réalisé dans le cadre de l'UE **NF06** (UTT), en binôme, entre octobre 2024 et janvier 2025.

## Sujet

Concevoir une petite application de type "vidéoclub / plateforme de films" (**MyMovies**) combinant :
- un **catalogue de films** et une interface graphique (IHM) en **Python**,
- un **moteur de recommandation** codé en **C**, branché sur l'application Python.

Le sujet imposait explicitement une architecture bi-langage : la logique de recommandation devait être écrite en C (calcul, structures de données, performance), tandis que la couche catalogue/vente/interface utilisateur devait être en Python, les deux communiquant entre eux (fichiers ou appels via `subprocess`/ctypes).

Le sujet complet et le plan de réalisation initial sont disponibles dans [documents/Sujet_du_projet.pdf](documents/Sujet_du_projet.pdf) et [documents/Plan_de_realisation.pdf](documents/Plan_de_realisation.pdf).

## Répartition du travail

- **Yves Chekoua** : moteur de recommandation en C (gestion des profils utilisateurs, calcul de similarité, génération des recommandations).
- **Arthur Bresson** : catalogue de films, interface graphique Tkinter, gestion du panier/des ventes.

## Ce qui a été fait

### Côté Python ([code/bdd_films.py](code/bdd_films.py), [code/fenetre.py](code/fenetre.py))
- `bdd_films.py` : base de données du catalogue, environ 90 films (titre, genre, image associée).
- `fenetre.py` : interface graphique **Tkinter**, affichage du catalogue par genre (romance, comédie, action, science-fiction, etc.), gestion d'un panier, gestion des profils utilisateurs, appel du moteur C via `subprocess` (compilation + exécution du binaire C à la volée).
- Bibliothèques utilisées : `tkinter`, `Pillow` (PIL, pour l'affichage des affiches de films), `subprocess`.

### Côté C ([code/test_c.c](code/test_c.c), [code/test_c2.c](code/test_c2.c))
- `test_c.c` : création et sauvegarde d'un profil utilisateur (matricule, nom, catégorie/acteur/réalisateur préféré) dans un fichier texte.
- `test_c2.c` : gestion de l'historique de films vus par utilisateur et calcul des recommandations par **filtrage collaboratif basé utilisateur**, via l'**indice de similarité de Jaccard** entre historiques de films vus. L'utilisateur le plus similaire au profil cible est identifié, et les films qu'il a vus (et que la cible n'a pas vus) lui sont recommandés.
- L'échange de données entre Python et C se fait par **fichiers texte** (`Utilisateurs.txt`, `matricule.txt`, `recommendations.txt`, etc.), et non par liaison binaire directe (ctypes) — un choix d'implémentation plus simple que ce qui était envisagé dans le plan initial.

### Données
- Pas de dataset externe (type MovieLens) : un catalogue **fictif** d'environ 90 films a été créé à la main, avec leurs affiches dans [code/img/](code/img/).

## Écarts par rapport au sujet initial

- Le sujet prévoyait également un module de **gestion des ventes** et un module d'**analyse/tableau de bord**. Ces deux modules ne sont pas présents dans le livrable final retenu ici — seuls le catalogue, l'IHM et le moteur de recommandation ont été finalisés.
- Aucune métrique d'évaluation quantitative (precision/recall, RMSE...) n'a été calculée : le projet reste à un niveau fonctionnel/démonstratif (filtrage collaboratif simple par Jaccard), sans benchmark formel.
- Une première version monolithique du programme C ([Projet/main.c](../Projet/main.c) dans le dossier source d'origine, non repris ici) regroupait déjà la création de profil et le calcul de recommandation dans un seul fichier avec un menu interactif ; cette version a été scindée et reprise dans `test_c.c` / `test_c2.c` pour le rendu final, c'est pourquoi elle n'a pas été conservée dans ce dossier propre.

## Outils utilisés

| Domaine | Outil / techno |
|---|---|
| Langages | C, Python 3 |
| IHM | Tkinter, Pillow (PIL) |
| Compilation C | GCC, appelé dynamiquement depuis Python via `subprocess` |
| Environnement de dev | VS Code, Code::Blocks (côté C) |
| Échange de données | Fichiers texte (format `;`-séparé) |
| Algorithme de recommandation | Filtrage collaboratif user-based, similarité de Jaccard |

## Organisation de ce dossier

```
systeme_recommandation_NF06/
├── README.md                  → ce fichier
├── rapport_synthese.md         → rapport de synthèse (objectifs, démarche, résultats, limites)
├── documents/
│   ├── Sujet_du_projet.pdf     → sujet initial du projet
│   ├── Plan_de_realisation.pdf → plan de réalisation prévu
│   └── Rapport_MyMovies.pdf    → rapport / livrable final original remis pour l'évaluation
└── code/
    ├── bdd_films.py             → catalogue de films
    ├── fenetre.py               → interface graphique Tkinter
    ├── test_c.c                 → création de profil utilisateur (C)
    ├── test_c2.c                → historique de visionnage + recommandation par Jaccard (C)
    ├── icone.ico                → icône de l'application
    └── img/                     → affiches des films du catalogue
```

Les fichiers temporaires/générés à l'exécution (binaires `.exe`/`.o`, base SQLite vide, fichiers `__pycache__`, fichiers texte d'échange runtime comme `Utilisateurs.txt` ou `recommendations.txt`, fichiers de projet Code::Blocks) n'ont pas été conservés : ils sont régénérés automatiquement à l'exécution et n'ont pas d'intérêt à être versionnés sur GitHub.

## Comment lancer le projet

1. Avoir Python 3 installé avec `pillow` (`pip install pillow`) et un compilateur C (GCC) accessible dans le PATH.
2. Se placer dans le dossier `code/`.
3. Lancer l'interface graphique :
   ```
   python fenetre.py
   ```
4. L'application compile et exécute les fichiers C (`test_c.c`, `test_c2.c`) à la demande, via `subprocess`, pour la gestion des profils et le calcul des recommandations.
