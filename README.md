# Sportivio — Coach entraînement

Application web de coaching sportif : natation, cyclisme, course, trail et musculation.

- Deux façons de démarrer : créer soi-même son programme (choix des jours, séances composées librement et répétées chaque semaine) ou laisser le coach IA générer le planning.
- Choix des sports, du nombre de séances par semaine, des objectifs, du niveau et du temps disponible.
- Coach IA interne (moteur de règles) qui propose chaque semaine un plan différent, organisé en cycles de 4 semaines.
- Séances de musculation détaillées : exercices, séries, répétitions, temps de récupération, durée estimée et schéma du corps avec les muscles travaillés en rouge.
- Bibliothèque de 129 exercices de musculation (dont 33 sur machine), chacun avec un schéma départ → arrivée montrant en rouge les muscles travaillés.
- Coach IA disponible même en programme personnel : il compose une séance (pectoraux, dos, jambes, fractionné…) et donne son avis sur le programme (repos, équilibre poussée/tirage, volume par muscle).
- Suppression d'une séance depuis sa carte (cette semaine ou toutes les semaines) et création de modèles de zéro.
- Ordre des exercices modifiable (flèches ↑ ↓) dans les séances et les modèles.
- Modèles de séance : enregistrer une séance (ou une séance du carnet), la modifier, et la reprogrammer à une date ou chaque semaine.
- Pensée pour le téléphone : barre d'onglets en bas de l'écran, chrono et fenêtres adaptés.
- Séances modifiables : jour, sport, exercices, séries, récup, blocs ; ajout et suppression.
- Chrono de récupération intégré (lancé automatiquement quand une série est cochée).
- Carnet d'entraînement avec bilan hebdomadaire et volume des 8 dernières semaines.

- Fenêtre « Mise à jour disponible » dès qu'une nouvelle version est en ligne, puis « Quoi de neuf ? » après la mise à jour.

## Publier une nouvelle version

1. Augmenter le numéro dans `<meta name="app-version" content="…">` (ex. 1.5 → 1.6).
2. Ajouter les nouveautés en tête du tableau `CHANGES` dans `index.html`.
3. Pousser sur `main` : les utilisateurs ayant l'application ouverte sont prévenus dans les minutes qui suivent.

Tout tient dans un seul fichier `index.html`, sans dépendance. Les données sont enregistrées dans le navigateur (localStorage).
