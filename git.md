# Résumé coaching 4
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.
```

## 1. Explication et justification du git workflow utilisé

### 1.1 Pourquoi un workflow Git ?
Un bon workflow Git est essentiel pour assurer une collaboration efficace entre les membres de l’équipe, éviter les conflits de code et garantir la qualité du projet. Notre projet nécessitant une structure bien définie entre le backend en **Node.js**, le frontend en **React Native**, et l'intégration de **Firebase et PostgreSQL**, nous avons choisi un workflow adapté pour gérer ces différentes parties de manière organisée.

### 1.2 Workflow adopté : **Git Flow**
Nous utilisons **Git Flow**, un modèle de gestion de branches bien adapté aux projets en équipe.

#### 1.2.1 Structure des branches
- **Main (ou `main`)** : Contient uniquement du code stable et validé, prêt à être déployé.
- **Develop (ou `develop`)** : Contient les fonctionnalités en cours de développement avant d’être fusionnées dans `main`.
- **Feature branches (`feature/nom-de-la-fonctionnalité`)** : Branches dédiées au développement de nouvelles fonctionnalités.
- **Bugfix branches (`bugfix/description-du-bug`)** : Utilisées pour corriger des erreurs sur `develop` avant de les fusionner.
- **Hotfix branches (`hotfix/description-du-problème`)** : Créées directement à partir de `main` pour corriger rapidement un bug critique.
- **Release branches (`release/version-x.y.z`)** : Préparent une nouvelle version avant d’être fusionnées dans `main`.

#### 1.2.2 Cycle de travail typique
1. **Création d’une nouvelle fonctionnalité**
   ```bash
   git checkout develop
   git pull origin develop
   create branch feature/nom-de-la-fonctionnalité
   git checkout -b feature/nom-de-la-fonctionnalité
   ```
2. **Développement et commits**
   - Les modifications sont régulièrement commitées :
     ```bash
     git add .
     git commit -m "Ajout de la fonctionnalité X"
     git push
     ```
3. **Fusion avec `develop` une fois terminé**
   ```bash
   git checkout develop
   git pull origin develop
   git merge feature/nom-de-la-fonctionnalité
   git push origin develop
   ```
4. **Préparation d’une version stable**
   - Une branche `release` est créée et testée avant fusion dans `main`.
5. **Déploiement et hotfix**
   - Une fois validée, la version est fusionnée dans `main` et un tag de version est ajouté.

### 1.3 Outils utilisés
- **GitHub** : Hébergement et gestion des branches du projet.
- **GitHub Actions** : Automatisation des tests et déploiements.
- **GitKraken / SourceTree** : Interfaces graphiques pour gérer le workflow Git plus facilement.
- **Husky + Lint-Staged** : Vérification des commits avec des hooks Git (eslint, prettier).

### 1.4 Organisation et bonnes pratiques
- **Pull Requests (PRs) obligatoires** : Toute fusion dans `develop` ou `main` passe par une PR.
- **Revue de code** : Un autre membre de l’équipe doit approuver la PR avant fusion.
- **Branches bien nommées** : Standardisation des noms (`feature/login-system`, `bugfix/fix-login-button`).
- **Petits commits fréquents** : Facilite la relecture et évite les conflits majeurs.
- **Documentation** : Chaque PR doit inclure une description détaillée des changements.

### 1.5 Mise en place du workflow
Tous les membres de l’équipe utilisent déjà **Git Flow** et travaillent sur des branches dédiées. Les commits et pull requests sont suivis via **GitHub Projects**, garantissant une bonne gestion du développement.

Ce workflow assure une gestion efficace du code source, réduit les conflits et facilite la collaboration pour un développement structuré et maintenable.
