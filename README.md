# MusicStream + AURAL

## Application Android — MusicStream
App Android (Kotlin + Jetpack Compose) : recherche YouTube Data API v3 + lecteur YouTube officiel (IFrame Player). Pas de téléchargement, pas d'extraction audio.

### Build avec GitHub
1. Settings → Secrets and variables → Actions → New repository secret : `YT_API_KEY` (clé YouTube Data API v3).
2. Onglet Actions → « Build APK » → Run workflow (ou simple push).
3. Télécharge l'artefact `musicstream-apk` → `app-debug.apk`, puis installe-le sur le téléphone.

### Clé API
Google Cloud Console → nouveau projet → activer « YouTube Data API v3 » → Identifiants → créer une clé API (restreindre à cette API). La clé peut aussi être saisie dans Réglages de l'app.

### Build local
`gradle assembleDebug` (JDK 17, Android SDK 34) puis `adb install -r app/build/outputs/apk/debug/app-debug.apk`.

---

## Site web — AURAL
AURAL est le site de découverte et d'écoute musicale du projet. Son code est dans [`aural/index.html`](aural/index.html). Il propose la recherche de titres et d'artistes, des genres musicaux, les tendances Audius, un lecteur intégré, les favoris et l'historique local.

### Lancer le site
Ouvre `aural/index.html` dans un navigateur ou déploie le dossier `aural` sur Netlify en choisissant `aural` comme répertoire de publication. Aucun build n'est nécessaire.

### Source musicale et limites
Le catalogue et le flux audio utilisent l'API publique Audius. La disponibilité des titres dépend du catalogue Audius. Les droits d'utilisation et les conditions du fournisseur s'appliquent à chaque morceau ; ce site ne donne pas de licence générale de redistribution musicale.
