# Mon Cycle — première version

## Tester rapidement
- Ouvre `index.html` dans un navigateur récent pour tester l'interface.
- Pour l'installation PWA et le mode hors ligne, publie le dossier sur un hébergement HTTPS (par exemple GitHub Pages), puis ouvre l'adresse sur ton téléphone.
- Sur iPhone : Safari > Partager > Sur l'écran d'accueil.
- Sur Android : Chrome > menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil.

## Fonctionnalités présentes
- Code à 4 chiffres (empreinte SHA-256 du code dans le stockage local).
- Dates de début et fin des règles.
- Calendrier avec jours de règles saisis, fenêtre fertile et ovulation estimées.
- Journal humeur, symptômes, douleur, énergie et notes.
- Moyennes et historique.
- Assistante locale basée sur des règles simples.
- Export/import JSON.

## Confidentialité — à lire
Les données restent dans le stockage local du navigateur. Le code verrouille l'interface mais **ne chiffre pas les données du navigateur** : ce prototype ne doit pas être considéré comme un coffre-fort médical. Un accès technique au profil du navigateur ou aux outils de développement peut contourner le verrouillage. Avant d'y mettre des données très sensibles, il faudra ajouter un stockage chiffré robuste et une procédure de récupération.

La conversation IA avancée n'est pas encore connectée. Ne place jamais une clé API dans le code de l'application. La prochaine étape sera de choisir un fournisseur et de mettre en place un relais serveur sécurisé, avec consentement explicite et minimisation des données envoyées. Les prédictions de fertilité ne sont pas une contraception.

## Fichiers
- `index.html` : application
- `manifest.json` : paramètres PWA
- `sw.js` : cache hors ligne
