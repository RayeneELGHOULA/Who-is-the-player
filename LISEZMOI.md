# Who is the player 1vs1 — APK et Play Store

Le jeu marche en **local** (un téléphone) sans rien configurer. Le **mode en ligne** (code de salle à 4 lettres, jusqu'à 6 joueurs, un téléphone chacun) a besoin de Firebase (gratuit).

## Étape 1 — Activer le mode en ligne (une seule fois, ~10 min)
1. https://console.firebase.google.com → **Ajouter un projet**.
2. **Build → Realtime Database → Créer**. Onglet **Règles** : colle le contenu de `firebase-rules.json`, puis **Publier**.
3. **Paramètres du projet → Vos applications → icône Web `</>`** : enregistre une appli web, copie les valeurs de `firebaseConfig` dans `www/config.js` (le champ `databaseURL` est obligatoire).

## Étape 2 — Choisis comment obtenir l'appli

### Option A : l'installer comme une appli, tout de suite (sans APK)
1. Va sur https://app.netlify.com/drop et glisse le dossier **www** → tu obtiens un lien.
2. Ouvre le lien dans Chrome sur Android → menu ⋮ → **Installer l'application**. L'icône apparaît sur l'écran d'accueil. Tes amis font pareil et jouent avec le code.

### Option B : obtenir le fichier APK (construit dans le cloud, rien à installer)
1. Crée un compte gratuit sur https://github.com puis un nouveau dépôt (**New repository**).
2. Sur ordinateur : dézippe ce dossier, puis dans le dépôt **Add file → Upload files** et glisse **tout le contenu** (dossiers `www` et `.github` compris ; si `.github` est invisible, affiche les fichiers cachés). Clique **Commit changes**.
3. Onglet **Actions → « 1 - Construire l'appli Android » → Run workflow**. Attends 6 à 10 minutes.
4. Ouvre l'exécution terminée, en bas télécharge **APK-de-test** (un zip), dézippe-le : `app-debug.apk`. Envoie-le sur ton téléphone et installe-le (autorise les sources inconnues).

Cet APK de test sert à essayer l'appli. Il ne peut **pas** être envoyé sur le Play Store.

### Option C : publier sur le Play Store
Le Play Store demande un fichier **.aab** signé (pas un APK).
1. Crée un compte **Google Play Console** (25 $, une seule fois).
2. Dans GitHub : **Actions → « 0 - Créer ma clé de signature » → Run workflow**, choisis un mot de passe. Télécharge **ma-cle-de-signature** et garde `upload.keystore` et ton mot de passe en lieu sûr (cloud perso, gestionnaire de mots de passe). Sans eux, tu ne pourras plus mettre l'appli à jour.
3. **Settings → Secrets and variables → Actions → New repository secret**, crée 4 secrets :
   - `KEYSTORE_B64` : tout le texte du fichier `cle-en-texte.txt`
   - `KEYSTORE_PASSWORD` : ton mot de passe
   - `KEY_ALIAS` : `upload`
   - `KEY_PASSWORD` : ton mot de passe
4. Relance **« 1 - Construire l'appli Android »**. Cette fois, télécharge **AAB-pour-Play-Store** : `app-release.aab`.
5. Play Console : **Créer une appli → Tests internes → Créer une version** → envoie `app-release.aab` (accepte « Play App Signing »), ajoute des testeurs, puis passe en **Production**.
6. Fiche du store : icône 512×512 (`play-icon-512.png`), image de présentation 1024×500, captures d'écran, **politique de confidentialité** (dis que seuls un prénom et un code de salle temporaire sont enregistrés), formulaire « Sécurité des données », classification du contenu.

Avant la **première** publication, change l'identifiant `appId` dans `capacitor.config.json` (actuellement `com.whoistheplayer.game`). Il doit être unique et ne pourra plus changer ensuite.

## À savoir
- **Noms de clubs et de championnats** : ce sont des marques. L'appli n'utilise aucun logo officiel ; ajoute « non affilié aux clubs ou ligues » dans la fiche.
- **Données des joueurs** : vérifie que tu as le droit de réutiliser tes sources (ton fichier Premier League, la base OpenFootball pour les autres championnats).
- **Règles Firebase** : ouvertes pour que n'importe quel ami rejoigne avec le code. Les salles restent dans la base ; supprime-les de temps en temps depuis la console.
- **Mises à jour** : modifie les fichiers, relance « 1 - Construire », renvoie le nouvel `.aab` (le numéro de version augmente tout seul).
