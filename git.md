# Résumé coaching 4
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.
```

# Workflow Git Complet - RoadBook

## 1. Explication et justification du workflow Git utilisé

### 1.1 Pourquoi un workflow Git structuré ?

Un workflow Git bien défini est essentiel pour assurer une collaboration efficace entre les membres de l'équipe, éviter les conflits de code et garantir la qualité du projet. Notre projet RoadBook, développé en **React Native avec Expo**, nécessite une structure rigoureuse pour gérer les différentes phases de développement, des contributions externes aux déploiements en production.

### 1.2 Workflow adopté : Git Flow adapté avec gestion de la production

Nous utilisons une version adaptée de **Git Flow** qui intègre nos besoins spécifiques de déploiement mobile et de gestion des contributions externes. Ce workflow se distingue par sa gestion automatisée des builds via **EAS (Expo Application Services)** et son système de versioning intégré.

## 2. Structure des branches et cycle de développement

### 2.1 Branches principales

La branche **`main`** contient uniquement du code stable et validé, prêt pour la production. Chaque push sur cette branche déclenche automatiquement la création d'un build de production via EAS. 

La branche **`develop`** contient les fonctionnalités en cours de développement avant d'être fusionnées dans `main`. C'est ici que se retrouvent toutes les features terminées et testées individuellement.

La branche **`test-env`** sert d'environnement de pré-production où les fonctionnalités sont testées avant d'être fusionnées dans `main`. Elle permet de valider les builds et les déploiements avant la mise en production finale.

### 2.2 Branches de développement et cycle de travail

Les **feature branches** suivent la nomenclature `feature/nom-de-la-fonctionnalité` et sont créées à partir de `develop`. Le cycle typique comprend la création de la branche depuis develop, le développement avec commits réguliers, puis la fusion dans `develop` une fois la fonctionnalité terminée :

```bash
git checkout develop
git pull origin develop
git checkout -b feature/nom-de-la-fonctionnalité
# Développement et commits
git checkout develop
git pull origin develop
git merge feature/nom-de-la-fonctionnalité
git push origin develop
```

Les **bugfix branches** (`bugfix/description-du-bug`) sont utilisées pour corriger des erreurs identifiées lors des tests. Les **hotfix branches** (`hotfix/description-du-problème`) permettent de corriger rapidement des bugs critiques directement depuis `main`. Les **release branches** (`release/version-x.y.z`) préparent une nouvelle version avant d'être fusionnées dans `main`.

### 2.3 Gestion des contributions externes

La branche **`pr-exterior-dmz`** constitue une zone dédiée aux contributions externes. Les développeurs externes doivent créer leurs branches à partir de cette branche DMZ, garantissant ainsi une isolation complète de notre code principal. Cette approche sécurise notre workflow en permettant une revue approfondie des contributions externes avant toute intégration.

## 3. Système de versioning automatisé

### 3.1 Gestion des versions

Notre système de versioning utilise **standard-version** avec une configuration personnalisée qui synchronise automatiquement les versions entre `package.json` et `app.config.js`. Le fichier `.versionrc.json` définit les fichiers à mettre à jour lors de chaque release, incluant notre configuration Expo spécifique.

### 3.2 Scripts de release

Les scripts de release (`release`, `release:minor`, `release:major`) automatisent entièrement le processus de versioning. Ils mettent à jour tous les fichiers de configuration, génèrent le changelog automatiquement, et créent les tags Git nécessaires. Le script `full-release` combine la création de version et le push vers la branche de test.

## 4. Pipeline de déploiement et builds

### 4.1 Builds de production

Le pipeline de production se déclenche sur les tags de version majeure (format `v[0-9]+.0.0`) et les pushes sur `test-env`. Il utilise EAS CLI pour générer les builds Android en format AAB (Android App Bundle) pour le Google Play Store, ainsi qu'un build local en APK pour les tests internes. Le processus inclut la gestion automatique des keystores et certificats de signature.

### 4.2 Builds de développement 

Un pipeline séparé gère les builds de démonstration, déclenché par la branche `demo-build` ou les tags `demo-v[0-9]+.[0-9]+.[0-9]+`. Ces builds permettent de tester rapidement les fonctionnalités en cours de développement sans impacter le cycle de production.

### 4.3 Création automatique des releases

Le système génère automatiquement des releases GitHub avec les artefacts (APK et AAB), extrait les entrées pertinentes du changelog, et crée des pre-releases pour l'environnement de test. Les releases incluent une documentation automatique des changements et des liens vers les artefacts téléchargeables.

## 5. Automatisation et intégration continue

### 5.1 GitHub Actions

Nos workflows GitHub Actions orchestrent l'ensemble du processus de CI/CD. Ils gèrent la conversion AAB vers APK via bundletool, l'upload des artefacts, et la création automatique des pull requests de `test-env` vers `main` après validation.

### 5.2 Gestion des credentials

Le système gère de manière sécurisée les keystores Android, les tokens d'authentification Expo, et les secrets nécessaires au déploiement. Les credentials sont automatiquement injectés dans le processus de build sans exposition dans le code source.

## 6. Processus de contribution et revue

### 6.1 Pull Requests obligatoires et bonnes pratiques

Toute fusion vers `develop`, `main` ou `test-env` passe obligatoirement par une Pull Request avec revue de code par un autre membre de l'équipe. Les PRs doivent inclure une description détaillée des changements, des tests effectués, et respecter nos standards de code.

Nous appliquons des conventions de nommage strictes pour les branches (`feature/login-system`, `bugfix/fix-login-button`) et privilégions des petits commits fréquents pour faciliter la relecture et éviter les conflits majeurs. Chaque PR doit inclure une documentation des changements et être limitée à un seul sujet pour faciliter la maintenance.

### 6.2 Gestion des contributions externes

Les développeurs externes utilisent le fichier `CONTRIBUTING.md` présent dans `.github/` qui détaille le processus de contribution. Ils doivent forker le dépôt, créer leur branche depuis `pr-exterior-dmz`, et soumettre une PR claire et testée. L'équipe interne effectue ensuite une revue approfondie avant intégration éventuelle dans le projet principal.

## 7. Outils et technologies utilisés

### 7.1 Environnement de développement

L'équipe utilise **GitHub** pour l'hébergement et la gestion des branches, **EAS CLI** pour les builds mobiles, et **Expo Go** pour les tests en développement. Les interfaces graphiques comme **GitKraken** ou **SourceTree** facilitent la gestion du workflow pour les membres moins expérimentés avec Git en ligne de commande.

### 7.2 Automatisation et contrôles qualité

**GitHub Actions** orchestre tous nos processus automatisés, **standard-version** gère le versioning sémantique, et **bundletool** permet la conversion des formats de build Android selon les besoins de distribution. 

Des hooks Git via **Husky** et **lint-staged** assurent la qualité du code à chaque commit avec des vérifications ESLint pour la syntaxe et Prettier pour le formatage. Le système vérifie automatiquement le code avant chaque commit pour maintenir la cohérence du projet.

## 8. Mise en pratique et adoption

### 8.1 Formation de l'équipe

Tous les membres de l'équipe ont été formés à ce workflow et l'utilisent quotidiennement. Chaque développeur travaille sur des branches dédiées, effectue des commits réguliers avec des messages descriptifs, et participe aux revues de code.

### 8.2 Surveillance et amélioration

Le workflow est régulièrement évalué et amélioré selon les retours de l'équipe et les évolutions du projet. Les métriques de déploiement et la fréquence des conflits sont surveillées pour optimiser continuellement notre processus de développement.

Ce workflow assure une gestion efficace du code source, réduit les conflits, facilite la collaboration, et garantit un processus de déploiement fiable pour notre application mobile RoadBook.