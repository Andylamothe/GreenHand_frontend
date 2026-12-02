<img src=".github/assets/banniere.svg" width="100%" alt="GreenHand. Suis tes plantes et la météo, pose tes questions à GreenBot.">

GreenHand est une application mobile pour les personnes qui débutent en agriculture ou en jardinage. Elle réunit la météo, un inventaire de plantes et un assistant qui répond en français.

Ce dépôt contient l'application Expo. Le [dépôt parent](https://github.com/Lamotech-CA/Greenhand) présente le projet complet.

[L'installer](#installation) · [Ce qui reste à faire](#ce-qui-reste-à-faire) · [Contribuer](#contribuer)

## Ce que tu peux faire

- **Consulter la météo** : conditions du jour, puis graphiques d'humidité, de précipitations, de température et de vent.
- **Gérer tes plantes** : ajoute-les à ton inventaire, cherche-les, filtre-les par catégorie et note la date d'arrosage.
- **Garder des photos** : prends tes plantes en photo depuis l'application.
- **Demander conseil à GreenBot** : l'assistant répond avec Gemini, et tu peux sauvegarder ses recommandations.
- **Comparer les cultures** : azote, pH du sol, température et nutriments, en graphiques.
- **Choisir ton thème** : clair ou sombre.

## Installation

Il te faut Node.js, un téléphone ou un émulateur compatible avec Expo SDK 54, et une clé d'API Gemini.

```bash
git clone https://github.com/Andylamothe/GreenHand_frontend.git
cd GreenHand_frontend
npm install --legacy-peer-deps
```

L'option `--legacy-peer-deps` est nécessaire : sans elle, npm s'arrête sur un conflit de versions.

Crée ensuite un fichier `.env` à la racine. L'application ne démarre pas sans cette clé.

```ini
EXPO_PUBLIC_GEMINI_API_KEY=
```

> [!WARNING]
> Expo inclut les variables `EXPO_PUBLIC_` dans l'application. Utilise une clé de développement et ne publie pas de version qui la contient.

```bash
npm start
```

Les comptes, l'inventaire et les graphiques de cultures passent par l'API du projet. Son adresse se change dans `src/api/axiosInstance.jsx`.

Pour lancer les tests :

```bash
npm test
```

## Technologies

React Native 0.81, Expo 54, Axios, React Native Chart Kit et Lottie. La météo vient d'[Open-Meteo](https://open-meteo.com/) et les réponses de GreenBot de Gemini 2.5 Flash.

```text
src/
├── api/          Appels à l'API et à Open-Meteo
├── components/   Cartes, navigation et animations
├── context/      Thème et caméra
├── hooks/        Données des plantes et des graphiques
├── screens/      Un fichier par écran
├── services/     Gemini, plantes et météo
└── style/        Styles partagés
```

## Ce qui reste à faire

- Brancher l'analyse de santé des plantes : le bouton est en place, mais il ne lance encore aucune analyse.
- Ajouter les alertes de pluie et les prix du marché.
- Rendre la version web fonctionnelle : il lui manque une dépendance de Lottie.
- Traduire toute l'interface : certains écrans sont encore en anglais.

## Contribuer

Crée un fork, ouvre une branche, puis propose une pull request qui explique ton changement. La liste ci-dessus est un bon point de départ.

## Équipe

| Membre | Contributions |
| :-- | :-- |
| Andy Lamothe-Futu | Design de l'application, UI/UX de base, chatbot, thèmes clair et sombre |
| Sarah Charef | Documentation, utilisateurs, météo, analyse de données, frontend |
| Nadine Chargui | Conception du backend, analyse de données, photos |
| Ikram Saidi | Photos, météo, inventaire, conception du backend |
