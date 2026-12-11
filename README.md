# Challenge distance

Application web d'un seul fichier (`index.html`) pour un challenge de course entre classes : chaque élève mesure sa distance avec son téléphone (GPS et/ou podomètre), le classement des classes s'affiche en direct sur un écran géant.

## Mise en ligne avec GitHub Pages

1. Ouvrir `index.html` dans un navigateur, aller dans **Mise en route** et suivre les étapes Firebase (projet, connexions, base de données, règles).
2. À l'étape « Branche l'appli sur ton projet », coller la configuration Firebase puis **Télécharger mon appli** : on obtient un `index.html` déjà configuré.
3. Remplacer le `index.html` de ce dépôt par ce fichier configuré, puis l'envoyer sur GitHub.
4. Dans **Settings › Pages** : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
5. L'appli est disponible à l'adresse `https://<compte>.github.io/<dépôt>/`.

La configuration Firebase visible dans `index.html` n'est pas un secret : la sécurité repose sur les règles Firestore (page **Mise en route**, étape 3). Pensez à les republier après chaque mise à jour qui change leur numéro de version.

## Données personnelles

Ne jamais ajouter au dépôt les fichiers de réglages (`reglages-*.json`), les listes d'élèves ni les exports Excel : ils contiennent les noms et les codes personnels des élèves. Le fichier `.gitignore` les exclut par précaution.
