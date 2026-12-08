# DA Bio Studio — V1.0

Application statique de démonstration pour le suivi longitudinal de 13 marqueurs biologiques, selon la charte Discipline Athletic du 7 décembre 2026.

## Lancer localement

Ouvrir `index.html` dans un navigateur moderne ou, pour une recette équivalente à GitHub Pages, lancer `python -m http.server 8000` dans ce dossier puis ouvrir `http://localhost:8000`.

## Publication GitHub Pages (à effectuer après validation)

1. Créer le dépôt `carwars/da-bio-studio` (nom proposé).
2. Déposer le contenu de ce dossier à la racine du dépôt, y compris `.nojekyll`.
3. Dans Settings > Pages, choisir Deploy from a branch, branche `main`, dossier `/ (root)`.
4. Vérifier l'adresse proposée `https://carwars.github.io/da-bio-studio/` une fois la publication terminée.
5. Dans le portail, ajouter la tuile selon `portal/INTEGRATION.md`.

Aucune dépendance externe ni installation npm. Chemins relatifs compatibles avec un site projet GitHub Pages.

## Recette

- Ouvrir le splash et charger l'exemple fictif.
- Vérifier les 13 marqueurs, leurs libellés complets et leurs courbes.
- Modifier un bilan, ajouter une date, vérifier les écarts et les références.
- Tester PNG, impression/PDF, copie du bilan, export/import JSON.
- Vérifier clavier, zoom, affichage mobile, favicon et lien depuis le portail.

## Confidentialité

Prototype pour données fictives ou réellement anonymisées uniquement. Les données restent en mémoire pendant la session, sans serveur ni sauvegarde automatique. Les exports JSON et PNG ne sont pas chiffrés. Une pseudonymisation ne suffit pas à anonymiser des données médicales. Ne jamais déposer de résultats, de sauvegardes ni de données personnelles dans GitHub. Un usage réel avec des données de santé nécessite une évaluation des exigences de confidentialité, sécurité et conformité. Les repères ne constituent pas un diagnostic ni des objectifs thérapeutiques.
