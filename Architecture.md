# Résumé coaching 3
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.
+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Le backend suit une architecture **MVC (Modèle-Vue-Contrôleur)** organisée comme suit :

```
/backend
 ├── controllers/   # Contient la logique métier
 ├── models/        # Contient la définition des modèles de données
 ├── routes/        # Contient les définitions des routes API
 ├── middlewares/   # Gestion des middlewares pour l'authentification et la validation
 ├── config/        # Configuration (Base de données, variables d'environnement, etc.)
 ├── services/      # Logique de services métier
 ├── tests/         # Tests unitaires et d'intégration
 ├── index.js       # Point d'entrée principal du serveur
```

## 1.2 Diagramme de classes UML

![Diagramme de classes](./docs/uml_class_diagram.png)

**Explication :**
- Le **modèle utilisateur** gère les rôles et permissions.
- Le **modèle session** assure le suivi des connexions utilisateurs.
- Les **relations** entre les entités sont modélisées pour assurer l'intégrité des données.

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

### Schéma relationnel de la base de données

![Schéma relationnel](https://supabase.com/dashboard/project/enuwlkyqtvdfksnkyfjj/database/schemas)

La base de données repose sur **PostgreSQL** avec les principales entités suivantes :
- **Utilisateurs** : stocke les informations des comptes.
- **Sessions** : suit les connexions.
- **Transactions** : enregistre les interactions principales.

## 2.2 Résumé du fonctionnement général de l'application

L’application suit une architecture **client-serveur** avec un backend en **Node.js (Express.js)** et un frontend en **React Native**. 

![Architecture](./docs/system_architecture.png)

- **Frontend** : Application mobile avec React Native
- **Backend** : API REST en Express.js connectée à PostgreSQL
- **Base de données** : Stockage SQL optimisé pour la scalabilité
- **Authentification** : Gérée via JWT pour sécuriser l’accès utilisateur

## 2.3 Autres diagrammes de fonctionnement et d'architecture

- **Schéma de séquence** : [Schéma pas encore fait](./)
- **Flux d’authentification** : [Diagramme](./docs/auth_flow.png)

# 3. Frontend

## 3.1 Organisation du code

Le frontend suit une structure modulaire :

```
/frontend
 ├── src/
 │   ├── components/       # Composants réutilisables
 │   ├── screens/          # Pages de l'application
 │   ├── navigation/       # Gestion des routes et navigation
 │   ├── services/         # API calls et gestion des données
 │   ├── context/          # Gestion du state global avec Context API
 │   ├── styles/           # Styles globaux et thèmes
 │   ├── App.js            # Point d'entrée de l'application
```

## 3.2 Apparence

**Screenshots de l'application :**

- Screen réel de l'app : ![Login](https://ephec.sharepoint.com/:b:/s/DevIII-Etudiants2025-L04-Roadmap/EZg-_WdQr5JEu4JH010zBzsBKL14lKSt54xc0IT67O8GVA?e=2kt1Yf)
- Sur figma : ![Home](https://www.figma.com/design/8y0LndZv5cMLilWEWpsTZp/RoadBook?node-id=3-10&p=f&t=oKh8ewahKBWyJiff-0)

L’application évoluera selon les retours utilisateurs et l’itération des maquettes.

## 3.3 Apparence Finale :
```

kokog@LAPTOP-A26C46CA:/mnt/c/Users/kokog/StudioProjects/RoadBook$ tree -I "node_modules|.expo|coverage"
.
├── CLAUDE.md
├── README.md
├── TECHNICAL_DOCUMENTATION.md
├── app.json
├── client
│   ├── @ajkll__Roadbook.bak.jks
│   ├── CHANGELOG.md
│   ├── README-API-CONFIG.md
│   ├── README-TUNNEL.md
│   ├── __tests__
│   │   ├── __mocks__
│   │   │   └── help.md
│   │   ├── components
│   │   │   └── help.md
│   │   ├── e2e
│   │   │   └── help.md
│   │   ├── help.md
│   │   ├── integration
│   │   │   ├── help.md
│   │   │   ├── profileService.integration.test.ts
│   │   │   └── weatherService.integration.test.ts
│   │   ├── performance
│   │   │   ├── help.md
│   │   │   ├── profilePerformance.test.ts
│   │   │   └── weatherPerformance.test.ts
│   │   ├── security
│   │   │   └── help.md
│   │   └── uniTest
│   │       ├── DistanceChart.test.tsx
│   │       ├── help.md
│   │       ├── profileService.test.ts
│   │       ├── roadsStats.test.js
│   │       └── weatherService.test.ts
│   ├── add-default-exports.sh
│   ├── android
│   │   ├── app
│   │   │   ├── build.gradle
│   │   │   ├── debug.keystore
│   │   │   ├── proguard-rules.pro
│   │   │   └── src
│   │   │       ├── debug
│   │   │       │   └── AndroidManifest.xml
│   │   │       └── main
│   │   │           ├── AndroidManifest.xml
│   │   │           ├── java
│   │   │           │   └── com
│   │   │           │       └── roadbook
│   │   │           │           └── tracker
│   │   │           │               ├── MainActivity.kt
│   │   │           │               └── MainApplication.kt
│   │   │           └── res
│   │   │               ├── drawable
│   │   │               │   ├── ic_launcher_background.xml
│   │   │               │   └── rn_edit_text_material.xml
│   │   │               ├── drawable-hdpi
│   │   │               │   └── splashscreen_logo.png
│   │   │               ├── drawable-mdpi
│   │   │               │   └── splashscreen_logo.png
│   │   │               ├── drawable-xhdpi
│   │   │               │   └── splashscreen_logo.png
│   │   │               ├── drawable-xxhdpi
│   │   │               │   └── splashscreen_logo.png
│   │   │               ├── drawable-xxxhdpi
│   │   │               │   └── splashscreen_logo.png
│   │   │               ├── mipmap-anydpi-v26
│   │   │               │   ├── ic_launcher.xml
│   │   │               │   └── ic_launcher_round.xml
│   │   │               ├── mipmap-hdpi
│   │   │               │   ├── ic_launcher.webp
│   │   │               │   ├── ic_launcher_foreground.webp
│   │   │               │   └── ic_launcher_round.webp
│   │   │               ├── mipmap-mdpi
│   │   │               │   ├── ic_launcher.webp
│   │   │               │   ├── ic_launcher_foreground.webp
│   │   │               │   └── ic_launcher_round.webp
│   │   │               ├── mipmap-xhdpi
│   │   │               │   ├── ic_launcher.webp
│   │   │               │   ├── ic_launcher_foreground.webp
│   │   │               │   └── ic_launcher_round.webp
│   │   │               ├── mipmap-xxhdpi
│   │   │               │   ├── ic_launcher.webp
│   │   │               │   ├── ic_launcher_foreground.webp
│   │   │               │   └── ic_launcher_round.webp
│   │   │               ├── mipmap-xxxhdpi
│   │   │               │   ├── ic_launcher.webp
│   │   │               │   ├── ic_launcher_foreground.webp
│   │   │               │   └── ic_launcher_round.webp
│   │   │               ├── values
│   │   │               │   ├── colors.xml
│   │   │               │   ├── strings.xml
│   │   │               │   └── styles.xml
│   │   │               └── values-night
│   │   │                   └── colors.xml
│   │   ├── build.gradle
│   │   ├── gradle
│   │   │   └── wrapper
│   │   │       ├── gradle-wrapper.jar
│   │   │       └── gradle-wrapper.properties
│   │   ├── gradle.properties
│   │   ├── gradlew
│   │   ├── gradlew.bat
│   │   ├── sentry.properties
│   │   └── settings.gradle
│   ├── app
│   │   ├── (tabs)
│   │   │   ├── _layout.tsx
│   │   │   ├── api-test.tsx
│   │   │   ├── explorer.tsx
│   │   │   ├── index.tsx
│   │   │   ├── my-routes
│   │   │   │   ├── USING-API.md
│   │   │   │   ├── _layout.tsx
│   │   │   │   ├── my-roads.tsx
│   │   │   │   └── stats.tsx
│   │   │   ├── profile.md
│   │   │   ├── profile.tsx
│   │   │   └── start-drive.tsx
│   │   ├── AboutUsScreen.tsx
│   │   ├── CommunityScreen.tsx
│   │   ├── ConversationScreen.tsx
│   │   ├── DashboardScreen.tsx
│   │   ├── HelpScreen.tsx
│   │   ├── MarketplaceScreen.tsx
│   │   ├── MentorsScreen.tsx
│   │   ├── MyRoadbookScreen.tsx
│   │   ├── MyRoutesScreen.tsx
│   │   ├── OfflineSyncScreen.tsx
│   │   ├── PaymentScreen.tsx
│   │   ├── PrivacyScreen.tsx
│   │   ├── ProfileScreen.tsx
│   │   ├── SettingsScreen.tsx
│   │   ├── ShareScreen.tsx
│   │   ├── SkillsScreen.tsx
│   │   ├── StartDriveScreen.tsx
│   │   ├── TestScreen.js
│   │   ├── _layout.tsx
│   │   ├── api-proxy.ts
│   │   ├── assets
│   │   │   ├── fonts
│   │   │   │   └── SpaceMono-Regular.ttf
│   │   │   ├── help.me
│   │   │   ├── icones
│   │   │   │   ├── home.svg
│   │   │   │   ├── meteo
│   │   │   │   │   ├── brouillard.png
│   │   │   │   │   ├── mi-soleil-mi-nuageux.png
│   │   │   │   │   ├── nuageux.png
│   │   │   │   │   ├── orage.png
│   │   │   │   │   ├── pluvieux.png
│   │   │   │   │   └── soleil.png
│   │   │   │   ├── profile.svg
│   │   │   │   ├── record.svg
│   │   │   │   ├── routes.svg
│   │   │   │   ├── routier
│   │   │   │   │   ├── camion-icone.png
│   │   │   │   │   ├── camionette-icone.png
│   │   │   │   │   ├── moto-icone.png
│   │   │   │   │   ├── point-d-arrive-small.png
│   │   │   │   │   ├── point-de-depart-small.png
│   │   │   │   │   ├── recentrer.png
│   │   │   │   │   ├── visualisation-icone.jpg
│   │   │   │   │   ├── voiture-icone.png
│   │   │   │   │   └── voiture.png
│   │   │   │   └── search.svg
│   │   │   ├── images
│   │   │   │   ├── adaptive-icon.png
│   │   │   │   ├── favicon.png
│   │   │   │   ├── icon.png
│   │   │   │   ├── logo.png
│   │   │   │   ├── offlineBanner.png
│   │   │   │   ├── splash-icon.png
│   │   │   │   └── waiting-page.png
│   │   │   └── sounds
│   │   │       ├── click.wav
│   │   │       ├── error.wav
│   │   │       ├── gps-start.mp3
│   │   │       ├── menu-selection.wav
│   │   │       ├── notification-sound-1.mp3
│   │   │       ├── silence_15s.mp3
│   │   │       ├── succes.mp3
│   │   │       └── warning.wav
│   │   ├── auth
│   │   │   ├── login.tsx
│   │   │   └── register.tsx
│   │   ├── components
│   │   │   ├── ChronoWatcher.tsx
│   │   │   ├── EditScreenInfo.tsx
│   │   │   ├── NetworkSyncManager.tsx
│   │   │   ├── NotificationHandler.tsx
│   │   │   ├── ProtectedRoute.tsx
│   │   │   ├── SoundProvider.tsx
│   │   │   ├── SyncInitializer.tsx
│   │   │   ├── auth
│   │   │   │   └── RegisterForm.tsx
│   │   │   ├── common
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Card.tsx
│   │   │   │   ├── ClipBoardCopy.tsx
│   │   │   │   ├── CustomSlider.tsx
│   │   │   │   ├── GoBackHomeButton.tsx
│   │   │   │   └── Input.tsx
│   │   │   ├── componentTemplate.help
│   │   │   ├── help.me
│   │   │   ├── layout
│   │   │   │   ├── CustomDrawerContent.tsx
│   │   │   │   └── Header.tsx
│   │   │   ├── marketplace
│   │   │   │   ├── AddItemModal.tsx
│   │   │   │   ├── HistoryModal.tsx
│   │   │   │   ├── MarketplaceHeader.tsx
│   │   │   │   ├── MarketplaceItemCard.tsx
│   │   │   │   └── MarketplaceList.tsx
│   │   │   ├── modals
│   │   │   │   ├── ConfirmModal.tsx
│   │   │   │   ├── SessionEndModal.tsx
│   │   │   │   ├── StartButtonModal.tsx
│   │   │   │   └── TrajetOptionsModal.tsx
│   │   │   ├── parameters
│   │   │   │   ├── CommentToggle.tsx
│   │   │   │   ├── ProfileButton.tsx
│   │   │   │   ├── appInfoReport.tsx
│   │   │   │   └── soundCardParameters.tsx
│   │   │   ├── profile
│   │   │   │   ├── BadgesSection.tsx
│   │   │   │   ├── ConfirmModal.tsx
│   │   │   │   ├── Loading.tsx
│   │   │   │   ├── LoadingError.tsx
│   │   │   │   ├── LoadingOverlay.tsx
│   │   │   │   ├── NotificationsSection.tsx
│   │   │   │   ├── PrivacySection.tsx
│   │   │   │   ├── ProfileHeader.tsx
│   │   │   │   ├── ProfileInformation.tsx
│   │   │   │   ├── ProfileSyncManager.tsx
│   │   │   │   ├── ProfileTabs.tsx
│   │   │   │   ├── SecuritySection.tsx
│   │   │   │   └── index.tsx
│   │   │   ├── roadbook
│   │   │   │   ├── QueryCarousel.tsx
│   │   │   │   ├── RoadbookCard.tsx
│   │   │   │   ├── SessionForm.tsx
│   │   │   │   ├── TrajetsCarousel.tsx
│   │   │   │   └── WeatherCard.tsx
│   │   │   └── ui
│   │   │       ├── BottomNavigation.tsx
│   │   │       ├── ClearAllLocalStorage.tsx
│   │   │       ├── DistanceChart.tsx
│   │   │       ├── OfflineContent.tsx
│   │   │       ├── OfflineToast.tsx
│   │   │       ├── ProgressBar.tsx
│   │   │       ├── SyncBadge.tsx
│   │   │       ├── WeeklySummary.tsx
│   │   │       └── addRoadForm.tsx
│   │   ├── constants
│   │   │   ├── help.me
│   │   │   ├── sound.ts
│   │   │   └── theme.tsx
│   │   ├── context
│   │   │   ├── AuthContext.tsx
│   │   │   └── RoadContext.tsx
│   │   ├── file_actu.tsx
│   │   ├── hooks
│   │   │   ├── help.me
│   │   │   ├── useMarketplace.ts
│   │   │   ├── useNetworkStatus.ts
│   │   │   └── useSound.ts
│   │   ├── index.tsx
│   │   ├── objectives.tsx
│   │   ├── paymentConfirmation.tsx
│   │   ├── profile_user.tsx
│   │   ├── services
│   │   │   ├── api
│   │   │   │   ├── auth.api.ts
│   │   │   │   ├── badge.api.ts
│   │   │   │   ├── client.ts
│   │   │   │   ├── community.api.ts
│   │   │   │   ├── competencies.api.ts
│   │   │   │   ├── geocoding.api.ts
│   │   │   │   ├── getRouteInfo.ts
│   │   │   │   ├── index.ts
│   │   │   │   ├── marketplace.api.ts
│   │   │   │   ├── notification.api.ts
│   │   │   │   ├── privacy.api.ts
│   │   │   │   ├── roadbook.api.ts
│   │   │   │   ├── session.api.ts
│   │   │   │   ├── users.api.ts
│   │   │   │   ├── utils.ts
│   │   │   │   └── weather.ts
│   │   │   ├── config
│   │   │   │   └── env.ts
│   │   │   ├── firebase
│   │   │   │   ├── chats.ts
│   │   │   │   ├── commu.ts
│   │   │   │   ├── driveSession.ts
│   │   │   │   ├── firebaseConfig.ts
│   │   │   │   └── marketplace.ts
│   │   │   ├── help.me
│   │   │   ├── notification
│   │   │   │   └── notificationToast.ts
│   │   │   ├── printService.ts
│   │   │   ├── secureStorage.ts
│   │   │   └── sync
│   │   │       └── syncManager.ts
│   │   ├── store
│   │   │   ├── help.me
│   │   │   ├── slices
│   │   │   │   ├── appSoundSlice.ts
│   │   │   │   ├── authSlice.ts
│   │   │   │   ├── chronoSlice.ts
│   │   │   │   ├── commentSlice.ts
│   │   │   │   ├── locationSlice.ts
│   │   │   │   ├── networkSlice.ts
│   │   │   │   ├── roadbookSlice.ts
│   │   │   │   ├── syncSlice.ts
│   │   │   │   ├── vehicleSlice.ts
│   │   │   │   └── videoSlice.ts
│   │   │   └── store.ts
│   │   ├── types
│   │   │   ├── auth.types.ts
│   │   │   ├── axios.d.ts
│   │   │   ├── help.me
│   │   │   ├── marketplace.d.ts
│   │   │   ├── session.types.ts
│   │   │   └── weather.types.ts
│   │   └── utils
│   │       ├── UtilsSessionApi.ts
│   │       ├── dateUtils.ts
│   │       ├── firebase
│   │       │   └── driveSessionUtils.ts
│   │       ├── help.me
│   │       ├── logger.ts
│   │       ├── notifications.ts
│   │       ├── platform.ts
│   │       ├── soundPlayer.ts
│   │       ├── storageUtils.ts
│   │       ├── validation.ts
│   │       ├── video.ts
│   │       └── weatherUtils.ts
│   ├── app.config.js
│   ├── babel.config.js
│   ├── credentials
│   │   └── android
│   │       └── keystore.jks
│   ├── credentials.json
│   ├── eas.json
│   ├── eslint.config.mjs
│   ├── expo-env.d.ts
│   ├── expo-hooks
│   │   └── disable-bundle-compression.js
│   ├── guide.me
│   ├── help.me
│   ├── jest.config.mjs
│   ├── jest.setup.js
│   ├── keystore-base64.txt
│   ├── lint-results
│   │   └── report.json
│   ├── login.json
│   ├── package.json
│   ├── release.config.js
│   ├── run-api-tests.sh
│   ├── test-api-responses.ts
│   ├── test-api.js
│   ├── tsconfig.json
│   ├── update-app-config.js
│   ├── version-updater.js
│   └── yarn.lock
├── docs
│   └── api
│       └── api-endpoints.md
├── eas.json
├── eslint.config.mjs
├── guide.me
├── package.json
├── server
│   ├── ARCHITECTURE.md
│   ├── AUTH_SYSTEM.md
│   ├── DEPLOYMENT.md
│   ├── DEVELOPMENT.md
│   ├── Dockerfile
│   ├── Dockerfile.server.old
│   ├── README.md
│   ├── SIMPLIFIED-APPROACH.md
│   ├── archive_old
│   │   ├── check-db.sh
│   │   ├── create-test-users.sh
│   │   ├── docker
│   │   │   ├── Dockerfile.test
│   │   │   └── docker-compose.test.yml
│   │   ├── docs
│   │   │   ├── DEVELOPMENT-SIMPLIFIED.md
│   │   │   ├── DOCKER.md
│   │   │   ├── README-DOCKER.md
│   │   │   ├── README-TEST.md
│   │   │   └── TEST-API-README.md
│   │   ├── fix-permissions.sh
│   │   ├── launch-dev-complete.sh
│   │   ├── launch-dev-with-test.sh
│   │   ├── launch-dev.sh
│   │   ├── launch-test-containers.sh
│   │   ├── launch-test-environment.sh
│   │   ├── launch-test-simple.sh
│   │   ├── launch-test.sh
│   │   ├── progressive-seed.sh
│   │   ├── reset-env.sh
│   │   ├── seed-dev-database.sh
│   │   ├── test-api.sh
│   │   └── test-setup.sh
│   ├── best.practices
│   ├── build.sh
│   ├── connection-test.js
│   ├── createUser.ts
│   ├── curl-api-test.sh
│   ├── deploy.sh
│   ├── dist
│   │   ├── api
│   │   │   └── routes
│   │   │       ├── auth.routes.js
│   │   │       ├── badge.routes.js
│   │   │       ├── community.routes.js
│   │   │       ├── competency.routes.js
│   │   │       ├── dashboard.routes.js
│   │   │       ├── generic.routes.js
│   │   │       ├── index.js
│   │   │       ├── marketplace.routes.js
│   │   │       ├── notification.routes.js
│   │   │       ├── roadbook.routes.js
│   │   │       ├── session.routes.js
│   │   │       └── user.routes.js
│   │   ├── config
│   │   │   ├── firebase.js
│   │   │   ├── index.js
│   │   │   ├── migration.js
│   │   │   ├── prisma-manager.js
│   │   │   ├── prisma-serverless.js
│   │   │   └── prisma.js
│   │   ├── controllers
│   │   │   ├── auth.controller.js
│   │   │   ├── badge.controller.js
│   │   │   ├── community.controller.js
│   │   │   ├── competency.controller.js
│   │   │   ├── dashboard.controller.js
│   │   │   ├── marketplace.controller.js
│   │   │   ├── notification.controller.js
│   │   │   ├── roadbook.controller.js
│   │   │   ├── session.controller.js
│   │   │   └── user.controller.js
│   │   ├── index.js
│   │   ├── middleware
│   │   │   ├── auth.middleware.js
│   │   │   ├── errors.middleware.js
│   │   │   └── validation.middleware.js
│   │   ├── services
│   │   │   ├── auth.service.js
│   │   │   ├── badge.service.js
│   │   │   ├── community.service.js
│   │   │   ├── competency.service.js
│   │   │   ├── crud.service.js
│   │   │   ├── example-prisma-usage.js
│   │   │   ├── generic.service.js
│   │   │   ├── marketplace.service.js
│   │   │   ├── notification.service.js
│   │   │   ├── roadbook.service.js
│   │   │   ├── session.service.js
│   │   │   └── user.service.js
│   │   ├── tests
│   │   │   ├── check-test-env.js
│   │   │   ├── jest-setup.js
│   │   │   ├── mocks
│   │   │   │   ├── jest-extended.js
│   │   │   │   └── prisma.mock.js
│   │   │   ├── setup.js
│   │   │   ├── testcontainers-setup.js
│   │   │   └── utils
│   │   │       └── test-logger.js
│   │   └── utils
│   │       ├── badge-criteria.js
│   │       ├── logger-index.js
│   │       ├── logger.js
│   │       ├── statistics.js
│   │       ├── validation.js
│   │       └── vercel-logger.js
│   ├── dns
│   │   ├── named.conf
│   │   ├── named.conf.local
│   │   ├── named.conf.options
│   │   └── zones
│   │       ├── db.192.168.0
│   │       └── db.bephec.org
│   ├── docker-compose.dev.yml.old
│   ├── docker-compose.yml
│   ├── docker-compose.yml.old
│   ├── eslint.config.mjs
│   ├── init-letsencrypt.sh
│   ├── jest.config.mjs
│   ├── launch-dev.sh
│   ├── logs
│   │   ├── combined.log
│   │   ├── error.log
│   │   └── junit.xml
│   ├── nginx
│   │   ├── conf.d
│   │   │   └── default.conf
│   │   └── nginx.conf
│   ├── package-lock.json
│   ├── package.json
│   ├── prettier.config.mjs
│   ├── prisma
│   │   ├── migrations
│   │   │   ├── 20250319144704_init
│   │   │   │   └── migration.sql
│   │   │   ├── 20250408120545_init
│   │   │   │   └── migration.sql
│   │   │   ├── 20250421092048_add_all_modules
│   │   │   │   └── migration.sql
│   │   │   ├── 20250423071508_add_password_reset_model
│   │   │   │   └── migration.sql
│   │   │   ├── 20250425060953_add_profile_picture_fields
│   │   │   │   └── migration.sql
│   │   │   └── migration_lock.toml
│   │   ├── schema.prisma
│   │   └── seeds
│   │       ├── 01-users.ts
│   │       ├── 02-roadbooks.ts
│   │       ├── 03-sessions.ts
│   │       ├── 04-competencies.ts
│   │       ├── 05-community.ts
│   │       ├── 06-badges.ts
│   │       ├── 07-marketplace.ts
│   │       ├── 08-notifications.ts
│   │       ├── index.ts
│   │       ├── minimal-seed.ts
│   │       ├── progressive-seed.ts
│   │       └── seed.ts
│   ├── public
│   │   ├── README.md
│   │   ├── app.js
│   │   ├── index.html
│   │   ├── js
│   │   │   ├── api.js
│   │   │   ├── app.js
│   │   │   ├── config.js
│   │   │   ├── modules
│   │   │   │   ├── README.md
│   │   │   │   ├── auth.js
│   │   │   │   ├── badges.js
│   │   │   │   ├── community.js
│   │   │   │   ├── competencies.js
│   │   │   │   ├── notifications.js
│   │   │   │   ├── roadbooks.js
│   │   │   │   ├── sessions.js
│   │   │   │   └── users.js
│   │   │   └── ui.js
│   │   ├── marketplace-test.html
│   │   └── test-modules.html
│   ├── roadbook.sh
│   ├── setup-testing.sh
│   ├── setup.sh
│   ├── src
│   │   ├── BADGES.md
│   │   ├── COMMUNITY.md
│   │   ├── NOTIFICATIONS.md
│   │   ├── api
│   │   │   └── routes
│   │   │       ├── auth.routes.ts
│   │   │       ├── badge.routes.ts
│   │   │       ├── community.routes.ts
│   │   │       ├── competency.routes.ts
│   │   │       ├── dashboard.routes.ts
│   │   │       ├── generic.routes.ts
│   │   │       ├── index.ts
│   │   │       ├── marketplace.routes.ts
│   │   │       ├── notification.routes.ts
│   │   │       ├── roadbook.routes.ts
│   │   │       ├── session.routes.ts
│   │   │       └── user.routes.ts
│   │   ├── config
│   │   │   ├── PRISMA-CONNECTION.md
│   │   │   ├── firebase.ts
│   │   │   ├── index.ts
│   │   │   ├── migration.ts
│   │   │   ├── prisma-manager.ts
│   │   │   ├── prisma-serverless.ts
│   │   │   └── prisma.ts
│   │   ├── controllers
│   │   │   ├── auth.controller.ts
│   │   │   ├── badge.controller.ts
│   │   │   ├── community.controller.ts
│   │   │   ├── competency.controller.ts
│   │   │   ├── dashboard.controller.ts
│   │   │   ├── marketplace.controller.ts
│   │   │   ├── notification.controller.ts
│   │   │   ├── roadbook.controller.ts
│   │   │   ├── session.controller.ts
│   │   │   └── user.controller.ts
│   │   ├── index.ts
│   │   ├── middleware
│   │   │   ├── auth.middleware.ts
│   │   │   ├── errors.middleware.ts
│   │   │   └── validation.middleware.ts
│   │   ├── scripts
│   │   │   ├── MIGRATION-GUIDE.md
│   │   │   └── migrate-prisma-imports.js
│   │   ├── services
│   │   │   ├── auth.service.ts
│   │   │   ├── badge.service.ts
│   │   │   ├── community.service.ts
│   │   │   ├── competency.service.ts
│   │   │   ├── crud.service.ts
│   │   │   ├── example-prisma-usage.ts
│   │   │   ├── generic.service.ts
│   │   │   ├── marketplace.service.ts
│   │   │   ├── notification.service.ts
│   │   │   ├── roadbook.service.ts
│   │   │   ├── session.service.ts
│   │   │   └── user.service.ts
│   │   ├── tests
│   │   │   ├── auth.service.test.ts
│   │   │   ├── badge.controller.test.ts
│   │   │   ├── badge.service.test.ts
│   │   │   ├── basics.test.ts
│   │   │   ├── check-test-env.ts
│   │   │   ├── community.controller.test.ts
│   │   │   ├── community.service.test.ts
│   │   │   ├── competency.service.test.ts
│   │   │   ├── dashboard.controller.test.ts
│   │   │   ├── e2e
│   │   │   │   └── api.e2e.test.ts
│   │   │   ├── integration
│   │   │   │   ├── auth.integration.test.ts
│   │   │   │   └── test.integration.test.ts
│   │   │   ├── jest-setup.ts
│   │   │   ├── marketplace.controller.test.ts
│   │   │   ├── marketplace.service.test.ts
│   │   │   ├── mocks
│   │   │   │   ├── jest-extended.ts
│   │   │   │   └── prisma.mock.ts
│   │   │   ├── notification.controller.test.ts
│   │   │   ├── notification.service.test.ts
│   │   │   ├── roadbook.service.test.ts
│   │   │   ├── session.service.test.ts
│   │   │   ├── setup.ts
│   │   │   ├── statistics.test.ts
│   │   │   ├── testcontainers-setup.ts
│   │   │   ├── user.service.test.ts
│   │   │   └── utils
│   │   │       └── test-logger.ts
│   │   └── utils
│   │       ├── badge-criteria.ts
│   │       ├── logger-index.ts
│   │       ├── logger.ts
│   │       ├── statistics.ts
│   │       ├── validation.ts
│   │       └── vercel-logger.ts
│   ├── start-local-db.sh
│   ├── test-server.js
│   ├── test-setup.sh
│   ├── tsconfig.json
│   ├── validation.sh
│   └── vercel.json
├── wiki-destination
└── yarn.lock

123 directories, 538 files
```
