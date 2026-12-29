# AURAL — Plateforme musicale

AURAL est un site web de découverte et d'écoute musicale. Le dépôt est désormais consacré au site web ; l'ancienne application Android MusicStream a été retirée.

## Site
Le code du site se trouve dans [`aural/index.html`](aural/index.html). Il comprend une recherche de titres et d'artistes, des catégories musicales, les tendances Audius, un lecteur intégré, les favoris et l'historique local.

## Lancer en local
Ouvrir `aural/index.html` dans un navigateur. Aucun outil de compilation n'est nécessaire.

## Déploiement Netlify
Le fichier `netlify.toml` configure automatiquement `aural` comme répertoire publié. Connecter ce dépôt GitHub à un nouveau site Netlify ; chaque mise à jour de la branche `main` pourra ensuite être publiée automatiquement.

## API musicale gratuite
AURAL utilise l'API REST publique Audius (`https://api.audius.co/v1`). La formule gratuite documentée permet jusqu'à 10 requêtes par seconde et 500 000 requêtes par mois. Les endpoints de lecture seule sont généralement accessibles sans clé API ; une clé gratuite peut être créée pour bénéficier des limites du plan. Le catalogue Audius n'est pas l'intégralité de la musique mondiale.

Respecter les conditions de l'API Audius et les permissions propres à chaque contenu. L'utilisation de l'API ne confère pas une licence générale pour redistribuer ou exploiter commercialement tous les morceaux.
