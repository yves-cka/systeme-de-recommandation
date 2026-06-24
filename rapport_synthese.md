# Rapport de synthèse — MyMovies, système de recommandation de films

*Projet UE NF06 (UTT), réalisé en binôme entre octobre 2024 et janvier 2025.*
*Ce document est une synthèse rédigée a posteriori à partir du sujet, du plan de réalisation et du rapport (livrable) original ([documents/Rapport_MyMovies.pdf](documents/Rapport_MyMovies.pdf)).*

## 1. Contexte et objectifs

Le projet consistait à concevoir **MyMovies**, une application simulant une plateforme de location/visionnage de films, avec deux briques imposées par le sujet :

1. un **catalogue de films + interface utilisateur**, à développer en Python ;
2. un **moteur de recommandation**, à développer en **C**, communiquant avec la partie Python.

L'objectif pédagogique du sujet était de faire travailler ensemble deux langages aux paradigmes différents (Python haut niveau / C bas niveau) sur un même produit logiciel, et de mettre en pratique un algorithme simple de recommandation.

## 2. Plan de réalisation prévu

Le plan initial découpait le travail en plusieurs phases (cf. [documents/Plan_de_realisation.pdf](documents/Plan_de_realisation.pdf)) réparties entre le 15 octobre et le 5 janvier, avec une répartition des rôles :

- **Yves Chekoua** : conception et implémentation du moteur de recommandation en C (structures de données utilisateur/film, calcul de similarité, génération des suggestions).
- **Arthur Bresson** : conception du catalogue de films, de l'interface graphique, et de la gestion des ventes/du panier en Python.

Le sujet prévoyait initialement 4 grands blocs fonctionnels : catalogue, ventes, recommandation, et un module d'analyse/tableau de bord.

## 3. Démarche et choix techniques

### 3.1 Architecture bi-langage

La communication entre Python et C a été réalisée par **échange de fichiers texte** au format `;`-séparé (`Utilisateurs.txt`, `matricule.txt`, `film_vu.txt`, `recommendations.txt`...), plutôt que par une liaison binaire directe (ex. `ctypes`). Le code Python compile et exécute les programmes C à la volée via le module `subprocess` (appel à `gcc` puis exécution du binaire généré). Ce choix simplifie l'intégration au prix d'un couplage plus lâche et de performances moindres (compilation à chaque appel), mais reste cohérent avec un projet pédagogique de cette taille.

### 3.2 Catalogue et interface (Python)

- `bdd_films.py` définit la structure des films (titre, genre, image) et contient un catalogue fictif d'environ 90 films classés par genre (action, comédie, romance, science-fiction...), illustrés par des affiches stockées dans `code/img/`.
- `fenetre.py` construit l'interface graphique avec **Tkinter** : navigation par genre, affichage des affiches via **Pillow**, gestion d'un panier et des profils utilisateurs, et déclenchement des programmes C pour la création de profil et le calcul de recommandations.

### 3.3 Moteur de recommandation (C)

Le moteur de recommandation repose sur un **filtrage collaboratif basé utilisateur (user-based)**, avec comme mesure de similarité l'**indice de Jaccard** appliqué aux historiques de films vus par chaque utilisateur :

```
J(A, B) = |A ∩ B| / |A ∪ B|
```

où A et B sont les ensembles de films vus respectivement par deux utilisateurs.

- `test_c.c` gère la **création de profil utilisateur** (matricule généré automatiquement, nom, catégorie/acteur/réalisateur préférés) et leur sauvegarde dans un fichier texte.
- `test_c2.c` gère l'**historique de visionnage** par utilisateur, calcule la similarité de Jaccard entre l'utilisateur cible et tous les autres utilisateurs, sélectionne l'utilisateur le plus similaire, puis recommande les films que celui-ci a vus et que l'utilisateur cible n'a pas encore vus.

Ce choix algorithmique correspond directement à ce qui était demandé dans le sujet (filtrage collaboratif basé sur la similarité des profils), sans recourir à des méthodes plus avancées (factorisation matricielle, content-based filtering, apprentissage automatique), ce qui est cohérent avec le niveau attendu pour ce projet d'UE.

## 4. Résultats obtenus

- L'application fonctionne de bout en bout : un utilisateur peut créer un profil, parcourir le catalogue par genre, marquer des films comme vus, puis obtenir une recommandation calculée par le moteur C à partir des historiques d'autres utilisateurs.
- Aucune évaluation quantitative formelle (precision/recall, RMSE, validation croisée...) n'a été menée : le rapport original présente le fonctionnement et les choix de conception plutôt que des résultats chiffrés. Le projet reste à un niveau de **preuve de concept fonctionnelle**.
- Le catalogue est entièrement fictif (pas de dataset réel de type MovieLens) : la pertinence des recommandations n'a donc pas pu être confrontée à des données ou des retours utilisateurs réels.

## 5. Écarts par rapport au sujet et limites

- Les modules **gestion des ventes** et **analyse/tableau de bord**, prévus dans le sujet initial, n'ont pas été finalisés et n'apparaissent pas dans le livrable final.
- L'intégration Python ↔ C par fichiers texte et compilation à la volée est fonctionnelle mais peu robuste (pas de gestion d'erreurs avancée, recompilation à chaque appel, format de fichier fragile).
- Le moteur de recommandation ne gère qu'un seul "meilleur voisin" (le plus similaire), sans agrégation sur plusieurs voisins (top-k), ce qui limite la diversité et la robustesse des recommandations en cas de profils peu renseignés.
- Aucun mécanisme de gestion à froid ("cold start") n'est prévu pour les nouveaux utilisateurs sans historique.

## 6. Bilan

Le projet répond à l'objectif pédagogique principal du sujet : faire collaborer un module Python (catalogue + IHM) et un module C (recommandation) autour d'un algorithme de filtrage collaboratif simple et correctement implémenté (similarité de Jaccard). Les limites identifiées (modules manquants, absence d'évaluation quantitative, intégration par fichiers) sont cohérentes avec le périmètre d'un projet universitaire mené sur un trimestre, et constituent des pistes claires d'amélioration si le projet devait être repris.
