# Déploiement et Hébergement - RoadBook

# Résumé coaching 6.a

```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Mise en Ligne de l'Application

✅ **Application déployée** : https://roadbook.onrender.com/  
✅ **Frontend accessible** : Interface web responsive fonctionnelle  
✅ **API opérationnelle** : Endpoints documentés et testables  
✅ **Application mobile** : Build APK/AAB via EAS Build

## 2. Choix d'Hébergement et Justification

### Approche Initiale vs Solution Retenue

**Plan initial : Docker auto-hébergé**
```
Problèmes rencontrés :
❌ Pas d'IP publique disponible
❌ Pas de serveur dédié 24/7
❌ Complexité infrastructure pour un POC
```

**Solution adoptée : Cloud PaaS**
```
✅ Render.com (backend)
✅ Supabase (base de données PostgreSQL)
✅ EAS Build (build mobile)
✅ GitHub Actions (CI/CD)
```

### Comparatif des Solutions

| Critère | Docker Auto-hébergé | Render + Supabase + EAS |
|---------|---------------------|--------------------------|
| Coût | ~50€/mois (VPS) | 0€ (tier gratuit) |
| Complexité | Élevée | Faible |
| Disponibilité | Dépendante réseau local | 99.9% SLA |
| Scalabilité | Manuelle | Automatique |
| Maintenance | Complète | Gérée |

## 3. Configuration d'Hébergement

### Render.com (Backend)
```yaml
Service Type: Web Service
Runtime: Node.js 18
Instance: Free tier (512MB RAM, 0.1 CPU)
Region: Oregon (US-West)
Auto-deploy: Activé sur main branch
Health Check: /api/health
```

**Avantages Render :**
- Déploiement Git automatique
- HTTPS gratuit
- Logs centralisés
- Variables d'environnement sécurisées

### Supabase (Base de Données)
```yaml
Database: PostgreSQL 14
Storage: 500MB (gratuit)
Connections: 100 simultanées
Backup: Automatique quotidien
Region: EU-West (Dublin)
```

**Avantages Supabase :**
- PostgreSQL managed
- Interface d'administration
- API REST auto-générée
- Conformité RGPD (serveurs EU)

### EAS Build (Application Mobile)
```yaml
Build Service: Expo Application Services
Android: APK + AAB builds
Distribution: GitHub Releases
Credentials: Local keystore management
```

## 4. Coûts des APIs Externes

### APIs Utilisées et Tarification

| Service | Usage | Coût Actuel | Limite Gratuite | Coût Production |
|---------|-------|-------------|-----------------|-----------------|
| **Firebase** | Auth + Storage | 0€ | 50K MAU | ~20€/mois |
| **Geoapify** | Géolocalisation | 0€ | 3K req/jour | ~15€/mois |
| **OpenWeather** | Météo | 0€ | 1K req/jour | ~10€/mois |
| **Sentry** | Monitoring erreurs | 0€ | 5K erreurs/mois | ~26€/mois |
| **Expo Push** | Notifications | 0€ | Illimité gratuit | 0€ |

**Total API costs : 0€/mois (dev) → ~71€/mois (production)**

### Stratégie d'Optimisation des Coûts
- **Cache local** : Réduction des appels API météo
- **Géolocalisation batch** : Grouper les requêtes
- **Sentry sampling** : 10% en production
- **Firebase optimization** : Cleanup utilisateurs inactifs

## 5. Versionning et Déploiement (fonctionnel devops)

### Stratégie de Versionning
Le projet utilise **Semantic Versioning** avec `standard-version` :

```json
{
  "scripts": {
    "release": "standard-version",
    "release:minor": "standard-version --release-as minor",
    "release:patch": "standard-version --release-as patch", 
    "release:major": "standard-version --release-as major",
    "push-release": "git push --follow-tags origin test-env",
    "full-release": "yarn release && yarn push-release"
  }
}
```

### Configuration Versionning (.versionrc.json)
```json
{
  "bumpFiles": [
    "package.json",
    "package-lock.json",
    {
      "filename": "app.config.js",
      "updater": "./version-updater.js"
    }
  ],
  "scripts": {
    "prerelease": "echo 'Dernière version :' && git describe --tags --abbrev=0"
  }
}
```

### Workflow Git pour Déploiement
Référence complète : [Git Workflow Wiki](https://github.com/yanstart/roadbook/wiki/git)

**Branches principales :**
- `main` : Production stable
- `test-env` : Environnement de test
- `feature/*` : Développement features

## 6. Pipelines de Déploiement

### Pipeline Test Environment
```yaml
name: Test Env Release
triggers:
  - push: test-env branch
  - tags: v[0-9]+.0.0

jobs:
  build: # EAS Build + Local APK
  package: # AAB → APK conversion
  release: # GitHub Release (prerelease)
  create_pr: # Auto-PR vers main
```

### EAS Build Configuration
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true,
      "distribution": "store",
      "credentialsSource": "local",
      "android": {
        "buildType": "app-bundle",
        "gradleCommand": ":app:bundleRelease"
      }
    }
  }
}
```

### Pipeline Production (fonctionnel devops)
```yaml
name: Production Deploy
on:
  push:
    branches: [main]
    tags: [v*]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Unit Tests
        run: npm test
      - name: E2E Tests  
        run: npm run test:e2e
      
  deploy-backend:
    needs: test
    steps:
      - name: Deploy to Render
        run: curl -X POST ${{ secrets.RENDER_WEBHOOK }}
        
  deploy-mobile:
    needs: test
    steps:
      - name: EAS Build Production
        run: eas build --platform all --profile production
      - name: Submit to Stores
        run: eas submit --platform all
        
  notify:
    needs: [deploy-backend, deploy-mobile]
    steps:
      - name: Slack Notification
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
          -d "text= RoadBook v${{ github.ref_name }} déployé"
```

## 7. Monitoring et Observabilité

### Monitoring en Production

**Services de Monitoring :**
- **Render Metrics** : CPU, RAM, Response Time
- **Supabase Dashboard** : DB connections, queries/sec
- **Sentry** : Error tracking, performance monitoring
- **UptimeRobot** : Availability monitoring (gratuit)

### Configuration Sentry
```javascript
// app.config.js
sentry: {
  organization: "roadbookCorp",
  project: "roadbook",
  dsn: process.env.SENTRY_DSN
},
hooks: {
  postPublish: [{
    file: "sentry-expo/upload-sourcemaps",
    config: {
      organization: "roadbookCorp",
      project: "roadbook"
    }
  }]
}
```

### Alertes Configurées
```
✅ Service down (>5min) → Email + Slack
✅ Database connections >80% → Slack
✅ Response time >2s → Dashboard
✅ SSL expiration <30 days → Email
✅ API rate limits >90% → Slack
✅ Mobile crash rate >1% → Sentry
```

### Logs et Métriques
- **Backend Logs** : Render centralisé
- **Mobile Crashes** : Sentry + Expo Crashlytics
- **User Analytics** : Firebase Analytics
- **Performance** : Render metrics + Sentry Performance

## 8. Processus de Bug Reporting

### GitHub Issues Template
Le projet intègre un système de bug report automatisé :

```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: "Bug Report"
description: "Signaler un bug dans l'application RoadBook"
labels: ["bug"]
body:
  - type: textarea
    id: what-happened
    attributes:
      label: Description du bug
  - type: input
    id: version
    attributes:
      label: Version de l'app
  - type: dropdown
    id: platform
    attributes:
      options: [Android, iOS, Web]
```

### Integration App → Bug Report
Dans `AppInfo.tsx`, l'utilisateur peut directement créer un bug report :

```typescript
const openBugReport = () => {
  const email = 'HE202326@students.ephec.be';
  const subject = 'Bug Report - RoadBook';
  const body = `
App Version: ${Constants.expoConfig?.version}
Platform: ${Platform.OS}
Device: ${Constants.deviceName}`;
  
  Linking.openURL(`mailto:${email}?subject=${subject}&body=${body}`);
};
```

## 9. Configuration Serveur

### Variables d'Environnement
```bash
# Base de données
DATABASE_URL=postgresql://user:pass@db.supabase.co:5432/postgres

# Authentification
JWT_SECRET=******************
JWT_EXPIRES_IN=24h
REFRESH_TOKEN_SECRET=******************

# APIs externes
FIREBASE_API_KEY=******************
GEOAPIFY_API_KEY=******************
GEOAPIFY_API_KEY2=******************
WEATHER_API_KEY=******************
SENTRY_DSN=******************

# Configuration
NODE_ENV=production
PORT=10000
CORS_ORIGIN=https://roadbook-app.netlify.app
```

### Justification Configuration
- **RAM 512MB** : Suffisant pour API Node.js légère
- **PostgreSQL** : Base relationnelle pour intégrité données
- **HTTPS obligatoire** : Sécurité et conformité
- **EU Region** : Conformité RGPD
- **Local Credentials** : Sécurité keystore Android

## 10. Coûts et Évolutivité

### Coût Actuel : 0€/mois
- Render Free Tier : 750h/mois
- Supabase Free : 500MB + 100 connexions  
- EAS Build : 30 builds/mois gratuits
- APIs : Dans les limites gratuites

### Évolution Tarifaire Prévue
```
Infrastructure:
- Render Pro: 25$/mois (RAM 2GB, SLA 99.9%)
- Supabase Pro: 25$/mois (8GB, 500 connexions)

APIs externes:
- Firebase: ~20€/mois
- Geoapify: ~15€/mois  
- OpenWeather: ~10€/mois
- Sentry: ~26€/mois

Total Production: ~121€/mois (~110€)
```

### Stratégie de Scalabilité
- **Horizontal** : Load balancer Render + multiple instances
- **Database** : Connection pooling + read replicas
- **Cache** : Redis layer (Render Redis addon)
- **CDN** : Cloudflare pour assets statiques
- **Mobile** : EAS Build automation + store deployment

## 11. Automatisation Complète

### Déploiement Automatisé
**Trigger :** Merge sur `main`
**Actions automatiques :**
1. Tests unitaires et intégration
2. Build et validation
3. Déploiement backend (Render)
4. Build mobile (EAS)
5. Tests smoke post-déploiement
6. Notification équipe (Slack)
7. Release notes automatiques

### Stratégie de Rollback
```bash
# Rollback automatique si health check échoue
if ! curl -f https://roadbook.onrender.com/api/health; then
  render rollback --service=roadbook-backend
  
  # Notification équipe
  slack-notify "⚠️ Rollback automatique effectué"
fi
```

## 12. Fonctionnalités Utilisateur pour le Déploiement

### Page AppInfo
L'application inclut une page d'informations (`AppInfo.tsx`) qui :
- Affiche la version actuelle
- Permet de consulter les dernières releases GitHub
- Offre un lien direct pour signaler des bugs
- Montre les informations de debug (plateforme, device)

### Features Intégrées
- **About Us** : Informations sur l'équipe et le projet
- **Share Screen** : Partage de trajets et données
- **Version Tracking** : Suivi automatique des versions via l'API GitHub
- **Bug Reporting** : Email pré-rempli avec contexte technique

---

# Note supplémentairement des information plus orienté pratique sont disponible dans notre readme et dans les note technique des fichier md. repartie dans le code.

- [readme Global](https://github.com/Yanstart/RoadBook/blob/main/README.md)
- [readme Server](https://github.com/Yanstart/RoadBook/blob/main/server/README.md)
- voir également les guide.me , help.me ;

**Résultat** : Infrastructure de déploiement complète, professionnelle et automatisée, avec monitoring intégré, coût maîtrisé et scalabilité pour notre projet RoadBook.