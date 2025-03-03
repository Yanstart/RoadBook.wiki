## Introduction et contexte

Ce document a été conçu pour vous aider à comprendre la structure du projet, les technologies utilisées, et comment développer efficacement au sein de notre équipe.

RoadBook 360 est une application qui digitalise le carnet d'apprentissage à la conduite automobile (permis B) en Belgique, tout en offrant des fonctionnalités supplémentaires comme le suivi GPS, l'évaluation des compétences, et une communauté d'entraide.

## Structure du projet

Notre projet suit une architecture moderne avec une séparation claire entre le frontend et le backend, le tout organisé pour respecter la bonne pratique du monorepo:

```
roadbook/
├── .github/workflows/    # Configuration CI/CD
├── client/               # Frontend (React Native avec Expo)
├── server/               # Backend (Node.js/Express)
├── docs/                 # Documentation
├── docker/               # Configuration Docker
└── README.md             # Documentation principale
```

### Structure du frontend (dossier `client/`)

```
client/
├── src/
│   ├── components/       # Composants réutilisables
│   ├── screens/          # Écrans de l'application
│   ├── navigation/       # Configuration de navigation
│   ├── services/         # Services d'API, Firebase, etc.
│   ├── store/            # État global (Redux)
│   └── utils/            # Fonctions utilitaires
├── assets/               # Images, fonts, etc.
└── app.json              # Configuration Expo
```

### Structure du backend (dossier `server/`)

```
server/
├── src/
│   ├── api/              # Routes API
│   ├── controllers/      # Logique des contrôleurs
│   ├── models/           # Modèles de données
│   ├── services/         # Services métier
│   ├── middleware/       # Middleware Express
│   └── utils/            # Utilitaires
├── prisma/               # Schéma et migrations Prisma
└── firebase/             # Configuration Firebase Admin
```

## Technologies utilisées

### Frontend
- **React Native avec Expo**: Framework pour développer des applications mobiles cross-platform
- **TypeScript**: Langage de programmation ajoutant des types à JavaScript
- **React Navigation**: Bibliothèque de navigation entre écrans
- **Redux Toolkit**: Pour la gestion de l'état global
- **Formik + Yup**: Pour la gestion et validation des formulaires
- **React Native Maps**: Pour l'intégration de cartes

### Backend
- **Node.js avec Express**: Pour créer une API REST
- **PostgreSQL**: Base de données relationnelle
- **Prisma**: ORM pour interagir avec la base de données
- **Firebase**: Pour l'authentification, stockage de fichiers et notifications

### Infrastructure
- **Docker**: Conteneurisation pour uniformiser les environnements
- **GitHub Actions**: CI/CD intégré à GitHub

## Mise en route

### Prérequis
- Node.js (version recommandée: 16.x ou supérieure)
- npm ou yarn
- Git

### Installation

1. Clonez le dépôt:
```bash
git clone https://github.com/votre-organisation/roadbook.git
cd roadbook
```

2. Installez les dépendances du frontend:
```bash
cd client
npm install
```

3. Installez les dépendances du backend:
```bash
cd ../server
npm install
```

### Lancement de l'application en développement

#### Frontend

Pour tester sur mobile via Expo:
```bash
cd client
npx expo start --tunnel
```
Cette commande lancera l'application et générera un QR code. Scannez-le avec l'application Expo Go sur votre smartphone.

Pour tester dans le navigateur web:
```bash
cd client
npm run web
```

#### Backend
Le backend est encore en configuration, des instructions détaillées seront fournies prochainement.

## Outils de développement

### ESLint

ESLint est un outil qui analyse votre code pour détecter les problèmes potentiels. Il est configuré pour s'exécuter automatiquement avant chaque commit grâce à Husky.

**Pourquoi c'est important**: ESLint vous aide à maintenir un code propre et cohérent, et évite les erreurs courantes.

### Husky

Husky exécute des scripts à certains moments du cycle Git (comme avant un commit).

**Pourquoi c'est important**: Husky s'assure que le code respecte les standards de qualité avant d'être commité.

### Jest

Jest est un framework de test pour JavaScript.

**Pourquoi c'est important**: Les tests automatisés garantissent que votre code fonctionne comme prévu et continue de fonctionner après des modifications.

## Workflow de développement

1. **Créer une branche** pour votre fonctionnalité:
```bash
git checkout -b feature/nom-de-votre-fonctionnalite
```

2. **Développer** votre fonctionnalité en suivant les standards de code.

3. **Tester** votre code localement:
```bash
# Dans le dossier frontend ou backend selon où vous travaillez
npm test
```

4. **Committer** vos changements:
```bash
git add .
git commit -m "Description claire de vos changements"
```
Husky exécutera automatiquement ESLint avant le commit.

5. **Pousser** vos changements:
```bash
git push origin feature/nom-de-votre-fonctionnalite
```

6. **Créer une Pull Request** sur GitHub pour que votre code soit revu.

## Problèmes courants et solutions

### Erreurs ESLint

Si vous rencontrez des erreurs ESLint lors du commit:

1. Regardez les messages d'erreur pour comprendre le problème
2. Corrigez les problèmes dans votre code
3. Essayez de nouveau le commit

Pour certaines règles, vous pouvez ajouter un commentaire pour désactiver ESLint ponctuellement:

```javascript
// eslint-disable-next-line react/react-in-jsx-scope
```

### Problèmes avec Expo

Si l'application ne se lance pas correctement avec Expo:

1. Vérifiez que vous êtes dans le bon dossier (`client/`)
2. Essayez de redémarrer le serveur Expo: arrêtez-le (Ctrl+C) puis relancez-le
3. Effacez le cache: `npx expo start -c`

## Ressources utiles

- [[Documentation React Native](https://reactnative.dev/docs/getting-started)](https://reactnative.dev/docs/getting-started)
- [[Documentation Expo](https://docs.expo.dev/)](https://docs.expo.dev/)
- [[Documentation Redux Toolkit](https://redux-toolkit.js.org/introduction/getting-started)](https://redux-toolkit.js.org/introduction/getting-started)
- [[Documentation Express](https://expressjs.com/fr/)](https://expressjs.com/fr/)
- [[Documentation Prisma](https://www.prisma.io/docs/)](https://www.prisma.io/docs/)

## Besoin d'aide?

Si vous rencontrez des difficultés:
1. Consultez cette documentation
2. Recherchez des solutions en ligne
3. Demandez de l'aide à vos collègues/camarades via le canal discord/Teams dédié
4. Si vous êtes vraiment bloqué, contactez le responsable technique du projet (prof)

N'hésitez pas à contribuer à améliorer cette documentation si vous identifiez des points à clarifier!