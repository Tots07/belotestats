# Belote Stats – APK Android via GitHub Actions et Firebase App Distribution

Ce projet enveloppe l'application web (`www/index.html`) dans une application Android avec **Capacitor**.
À chaque `git push` sur la branche `main`, GitHub Actions construit un APK puis l'envoie à vos testeurs avec **Firebase App Distribution**.

## Contenu

| Fichier | Rôle |
|---|---|
| `www/index.html` | l'application web (la même que sur GitHub Pages) |
| `capacitor.config.json` | identifiant Android (`com.belotestats.app`) et nom de l'application |
| `package.json` | dépendances Capacitor |
| `assets/` | icône de l'application (utilisée pour générer les icônes Android) |
| `.github/workflows/android-distribute.yml` | le pipeline CI/CD |

Le dossier `android/` n'est pas dans le dépôt : il est généré à chaque exécution du pipeline.

## Mise en place (environ 30 minutes, une seule fois)

### 1. Créer le dépôt GitHub
1. Créez un dépôt sur github.com (privé ou public).
2. Envoyez-y tout le contenu de ce zip, à la racine du dépôt. Le dossier `.github` doit y être (il est caché dans certains explorateurs de fichiers).
   - Via le site : **Add file → Upload files**, en y glissant aussi le dossier `.github`.
   - Ou en ligne de commande : `git init`, `git add .`, `git commit`, `git remote add origin …`, `git push -u origin main`.

### 2. Enregistrer l'application Android dans Firebase
1. Console Firebase → votre projet `belotehistory` → roue dentée → **Paramètres du projet** → onglet **Général**.
2. **Ajouter une application** → icône Android.
3. Nom du package Android : `com.belotestats.app` (le même que dans `capacitor.config.json`).
4. Poursuivez l'assistant sans télécharger `google-services.json` (il n'est pas nécessaire) et sans ajouter de SDK.
5. De retour dans **Paramètres du projet → Vos applications**, copiez l'**ID de l'application**. Il ressemble à `1:365270849322:android:xxxxxxxxxxxx`.

### 3. Activer App Distribution et créer le groupe de testeurs
1. Console Firebase → menu **Release et surveillance → App Distribution** → **Commencer**.
2. Onglet **Testeurs et groupes** → **Ajouter un groupe** → nom exact : `testeurs`.
3. Ajoutez-y les adresses e-mail des personnes qui doivent recevoir l'application (vous y compris).

### 4. Créer le compte de service pour GitHub
1. Console Google Cloud (console.cloud.google.com), avec le même projet `belotehistory`.
2. Vérifiez que l'API **Firebase App Distribution API** est activée (menu **API et services → Bibliothèque**).
3. **IAM et administration → Comptes de service → Créer un compte de service**. Nommez-le par exemple `github-actions`.
4. Donnez-lui le rôle **Administrateur Firebase App Distribution** (Firebase App Distribution Admin).
5. Ouvrez ce compte de service → onglet **Clés** → **Ajouter une clé → Créer une clé → JSON**. Un fichier `.json` est téléchargé : gardez-le secret.

### 5. Ajouter les secrets dans GitHub
Dépôt GitHub → **Settings → Secrets and variables → Actions → New repository secret**, deux secrets :

| Nom | Valeur |
|---|---|
| `FIREBASE_APP_ID` | l'ID de l'application copié à l'étape 2 |
| `FIREBASE_SERVICE_ACCOUNT` | le **contenu entier** du fichier JSON de l'étape 4 |

### 6. Lancer le pipeline
- Il se lance à chaque push sur `main`. Pour le lancer à la main : onglet **Actions** → *Android APK vers Firebase App Distribution* → **Run workflow**.
- Comptez environ 5 à 10 minutes. Si tout est vert, les testeurs reçoivent un e-mail.
- L'APK est aussi téléchargeable depuis la page de l'exécution, dans la section **Artifacts**.

### 7. Installer sur le téléphone
Ouvrez l'e-mail d'invitation de Firebase sur le téléphone, installez l'application **Firebase App Tester** si elle est proposée, puis installez Belote Stats. Android demandera d'autoriser l'installation d'applications provenant de cette source.

## Mettre à jour l'application
Remplacez `www/index.html` dans le dépôt (même nom de fichier), puis validez. Le pipeline reconstruit l'APK et le renvoie. Le numéro de version Android augmente à chaque exécution du workflow.

## Ce qui se comporte différemment dans l'APK
- **Données et sessions :** les sessions partagées (Firebase Realtime Database) fonctionnent comme sur GitHub Pages. Les règles de la base doivent être publiées (voir le README de la version GitHub Pages).
- **Export PDF et sauvegarde :** le fichier est préparé puis la fenêtre de partage d'Android s'ouvre ; choisissez *Enregistrer dans Drive / Fichiers* ou une application de messagerie. Le générateur de PDF est chargé depuis internet : il faut une connexion au moment de l'export.
- **Bouton retour d'Android :** il suit la navigation de l'application et quitte depuis l'accueil.

## Limites
- L'APK construit est en mode **debug** : signé automatiquement avec une clé de test, parfait pour la distribution à des testeurs, mais pas publiable sur le Play Store. Pour le Play Store, il faudrait un keystore de production (stocké en secret GitHub) et la commande `./gradlew assembleRelease` ou `bundleRelease`.
- Ce pipeline n'a pas été exécuté avant de vous le remettre. Si une étape échoue, ouvrez le détail de l'étape en rouge dans l'onglet Actions et envoyez-moi le message d'erreur.

## Tester en local (facultatif)
Avec Node 20, Java 17 et Android Studio : `npm install`, `npx cap add android`, `npx cap sync android`, puis `npx cap open android`.
