# Suivi de ma tension : mise en ligne et synchronisation

## 1. Héberger l'application sur GitHub (gratuit)

L'hébergement ne contient que le code de l'application. Vos mesures ne sont jamais envoyées sur GitHub : elles restent dans votre téléphone (et, si vous l'activez, dans votre Google Drive). N'envoyez jamais un fichier CSV de mesures dans un dépôt GitHub public.

1. Créez un compte sur https://github.com (gratuit).
2. Cliquez sur **+** en haut à droite, puis **New repository**.
3. Nom : `tension`. Visibilité : **Public** (les pages gratuites l'exigent). Cliquez sur **Create repository**.
4. Cliquez sur **uploading an existing file**, puis glissez les 6 fichiers : `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`. Ils doivent être à la racine, pas dans un dossier. Cliquez sur **Commit changes**.
5. Allez dans **Settings** puis **Pages**. Dans « Build and deployment », choisissez **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
6. Attendez 1 à 2 minutes. L'adresse apparaît en haut de la page : `https://VOTRE-PSEUDO.github.io/tension/`

## 2. Installer sur le téléphone

Ouvrez l'adresse ci-dessus.
- **iPhone (Safari)** : Partager, puis **Sur l'écran d'accueil**.
- **Android (Chrome)** : menu ⋮, puis **Installer l'application**.

Ouvrez ensuite toujours l'appli par cette icône. Après la première visite, elle fonctionne aussi sans connexion.

## 3. Synchronisation avec Google Drive (facultatif)

L'application enregistre un fichier caché `tension.json` dans l'espace réservé à l'application de votre Drive. Il n'apparaît pas dans votre liste de fichiers. Il faut créer un identifiant client Google, gratuit :

1. Allez sur https://console.cloud.google.com et connectez-vous avec votre compte Google.
2. En haut, **Sélectionner un projet**, puis **Nouveau projet**. Nom : `tension`. Créez-le.
3. Menu **API et services**, puis **Bibliothèque**. Cherchez **Google Drive API** et cliquez sur **Activer**.
4. **API et services**, puis **Écran de consentement OAuth**. Type d'utilisateur : **Externe**. Renseignez le nom de l'appli (`Ma tension`) et votre email. À l'étape « Utilisateurs tests », ajoutez votre propre adresse Gmail (et celles des autres personnes qui l'utiliseront).
5. **Identifiants**, puis **Créer des identifiants**, puis **ID client OAuth**. Type : **Application Web**. Dans **Origines JavaScript autorisées**, ajoutez `https://VOTRE-PSEUDO.github.io` (sans `/tension` et sans `/` final). Cliquez sur **Créer**.
6. Copiez l'**ID client** (il se termine par `.apps.googleusercontent.com`).
7. Dans l'application, onglet **Export**, section « Synchronisation Google Drive » : collez l'ID, puis appuyez sur **Se connecter et synchroniser**.

Google affichera « Cette appli n'a pas été validée » : c'est normal pour une appli personnelle. Cliquez sur **Paramètres avancés**, puis **Accéder à Ma tension**.

Fonctionnement : la synchronisation fusionne les mesures de tous vos appareils sans doublons, et propage les suppressions. Après connexion, chaque enregistrement ou suppression se synchronise automatiquement pendant environ une heure. Ensuite, rappuyez sur le bouton.

## 4. Sauvegardes

Faites un export CSV de temps en temps. Si vous videz les données du navigateur sans synchronisation Google, l'historique local est perdu.
