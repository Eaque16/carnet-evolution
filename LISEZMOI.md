# Le carnet d'évolution · v2 « L'Atelier »
## Installer l'application sur Android

Ce dossier est une **PWA complète** (Progressive Web App) : une fois hébergée, elle
s'installe sur Android comme une vraie app (icône sur l'écran d'accueil, plein
écran, fonctionne **hors-ligne**, données conservées sur l'appareil).

## Contenu

- `index.html` : l'application entière (autonome)
- `manifest.webmanifest` : identité de l'app (nom, icônes, couleurs, plein écran)
- `sw.js` : service worker (cache hors-ligne, y compris les polices)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : icônes

## Étape 1 : héberger (2 minutes, gratuit)

Une PWA doit être servie en **HTTPS**. Trois options simples :

### Option A : GitHub Pages (recommandé)
```bash
# depuis ce dossier
git init && git add . && git commit -m "carnet v2"
git branch -M main
git remote add origin https://github.com/TON_USER/carnet-evolution.git
git push -u origin main
# puis sur GitHub : Settings → Pages → Branch: main → Save
# URL : https://TON_USER.github.io/carnet-evolution/
```

### Option B : Netlify Drop
Va sur https://app.netlify.com/drop et glisse ce dossier. URL immédiate.

### Option C : test local sur ton réseau (Debian)
```bash
python3 -m http.server 8080
# puis sur le téléphone (même Wi-Fi) : http://IP_DU_PC:8080
# note : l'installation PWA exige HTTPS ; en local, utilise plutôt
# `npx serve` + un tunnel (ex. `npx localtunnel --port 8080`)
```

## Étape 2 : installer sur le téléphone

1. Ouvre l'URL dans **Chrome** sur Android.
2. Menu ⋮ → **« Ajouter à l'écran d'accueil »** / **« Installer l'application »**
   (Chrome propose souvent une bannière d'installation automatiquement).
3. L'icône apparaît. L'app s'ouvre en plein écran, sans barre d'adresse,
   et fonctionne ensuite **sans connexion**.

Les données (habitudes, journal, sceaux) sont stockées dans le localStorage
de l'app installée : elles restent sur le téléphone. Utilise
**Réglages → Exporter** dans l'app pour sauvegarder ton JSON.

## Étape 3 (optionnelle) : un vrai APK

Si tu veux un fichier `.apk` signé (Play Store ou installation directe),
enveloppe cette PWA avec **Capacitor** depuis ton Debian :

```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Le carnet d'évolution" "ci.kouamelan.carnet" --web-dir .
npx cap add android
npx cap sync
# nécessite Android Studio ou le SDK en ligne de commande :
cd android && ./gradlew assembleDebug
# APK : android/app/build/outputs/apk/debug/app-debug.apk
```

Alternative sans rien installer : **PWABuilder** (https://www.pwabuilder.com)
— colle l'URL de ton hébergement (étape 1), il génère l'APK/AAB signable.

## Nouveautés de la v2

- **Chaîne du jour** : tes habitudes forment une rangée de primitives qui se
  remplissent une à une (remplace l'anneau générique).
- **Thème qui suit ta journée** : papier clair le jour, encre sombre après 19h
  (réglable : auto / clair / sombre).
- **Mode Focus** : chronomètre plein écran par habitude, coche automatique.
- **Sceau du soir** : tu scelles ta journée après le journal (+2, animation tampon).
- **Réparer hier** : une chaîne rompue se répare le lendemain (la chaîne survit,
  pas les points).
- **Revue de la semaine** et **empreinte 12 semaines** (heatmap) dans Évolution.
- **Export / import JSON** de toutes tes données (Réglages).
- Hors-ligne complet, aucune donnée ne quitte l'appareil.
