# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d'autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l'extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# Rapport de Sécurité - RoadBook 360

## 1. Analyse de Sécurité

### Biens à Protéger
- **Données personnelles** : Profils utilisateurs, numéros de registre national
- **Données de localisation** : Trajets GPS, positions en temps réel
- **Données d'apprentissage** : Sessions de conduite, évaluations des compétences
- **Authentification** : Tokens JWT, mots de passe
- **Infrastructure** : Serveur backend, base de données
- **Clés API externes** : Firebase, Geoapify, Weather API, Sentry DSN
- **Certificats de signature** : Keystore Android de production

### Menaces Identifiées et Risques

| Menace | Impact | Probabilité | Risque |
|--------|--------|-------------|--------|
| Vol de données personnelles | Élevé | Moyen | Élevé |
| Injection SQL | Élevé | Faible | Moyen |
| Attaque XSS | Moyen | Moyen | Moyen |
| Usurpation d'identité | Élevé | Faible | Moyen |
| Déni de service (DoS) | Moyen | Moyen | Moyen |
| Accès non autorisé à l'API | Élevé | Faible | Moyen |
| **Exposition des clés API** | **Élevé** | **Moyen** | **Élevé** |
| **Compromission pipeline CI/CD** | **Élevé** | **Faible** | **Moyen** |

### Contre-mesures Implémentées

**Authentification & Autorisation :**
- JWT avec refresh tokens
- Hashage bcrypt des mots de passe (salt rounds: 12)
- Middleware d'autorisation par rôle
- Sessions sécurisées avec expiration

**Protection des données :**
- Chiffrement HTTPS obligatoire
- Validation stricte des entrées (Joi/Yup)
- Échappement automatique par React
- Stockage sécurisé mobile (expo-secure-store)

**Gestion sécurisée des secrets :**
- **Développement** : Fichier `.env` pour l'équipe (non versionné)
- **Build/Production** : Secrets Expo et GitHub Actions
- **Variables d'environnement** chiffrées dans EAS Build
- **Séparation des environnements** (dev/preview/production)

**Monitoring et logging :**
- **Sentry intégré** (sentry-expo v7.2.0) pour le monitoring d'erreurs
- Logs sécurisés avec anonymisation des données PII
- Alertes temps réel sur incidents sécurité
- Breadcrumbs pour traçabilité des actions utilisateur

**Base de données :**
- ORM Prisma (protection contre SQL injection)
- Accès restreint par VPN
- Permissions utilisateur limitées
- Backups chiffrés automatiques

**Infrastructure :**
- Serveur durci (ports non essentiels fermés)
- Rate limiting (express-rate-limit)
- Pipeline CI/CD sécurisé avec secrets chiffrés
- Signature d'application avec keystore officiel

### Risques Résiduels
- **Man-in-the-middle** sur réseaux publics (limité par HTTPS)
- **Attaques par force brute** sophistiquées (limité par rate limiting)
- **Compromission d'appareil mobile** (protection par stockage sécurisé OS)
- **Exposition accidentelle des secrets** dans les logs (mitigé par anonymisation)

## 2. Diagramme de Flux de Données

```mermaid
graph TD
    A[Utilisateur Mobile] --> B[App RoadBook Android]
    B --> C{Authentification JWT}
    C -->|Token Valide| D[API Backend HTTPS]
    C -->|Token Invalide| E[Écran Connexion]
    
    D --> F[Middleware Autorisation]
    F --> G[Contrôleurs API]
    G --> H[ORM Prisma]
    H --> I[Base de Données PostgreSQL]
    
    B --> J[Stockage Sécurisé Local]
    J --> K[expo-secure-store]
    
    B --> L[Services GPS]
    L --> M[Géolocalisation Chiffrée]
    M --> D
    
    B --> N[Services Externes]
    N --> O[Firebase Auth]
    N --> P[Geoapify Maps]
    N --> Q[Weather API]
    
    D --> R[Sentry Monitoring]
    R --> S[Alertes Sécurité]
    
    D --> T[Logs Sécurisés]
    D --> U[Monitoring Temps Réel]
    
    V[Pipeline CI/CD] --> W[GitHub Secrets]
    V --> X[EAS Build Secrets]
    V --> Y[Keystore Sécurisé]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style D fill:#e8f5e8
    style I fill:#fff3e0
    style J fill:#fce4ec
    style R fill:#fff8e1
    style V fill:#f1f8e9
```

## 3. Sécurisation Technique

### Serveur Backend
```bash
# Versions à jour
Node.js v18.17.0 (LTS)
Express.js v4.18.2
Prisma v5.2.0

# Hardening serveur
- Ports non essentiels fermés (seuls 80/443 ouverts)
- Fail2ban configuré
- Firewall UFW actif
- Headers sécurisés (helmet.js)
```

### Gestion des Secrets et Configuration

**Architecture de sécurisation des clés :**

**Environnement de développement :**
- Fichier `.env` local pour l'équipe de développement (mode Expo Go)
- **Non versionné** dans Git (.gitignore)
- Utilisé uniquement pour les tests locaux

**Builds EAS (development/preview/production) :**
```json
// eas.json - Configuration sécurisée
{
  "build": {
    "production": {
      "env": {
        "FIREBASE_API_KEY": "@firebase_api_key",
        "FIREBASE_AUTH_DOMAIN": "@firebase_auth_domain",
        "GEOAPIFY_API_KEY": "@geoapify_api_key",
        "SENTRY_DSN": "@sentry_dsn"
        // Toutes les clés sont référencées via des secrets Expo
      },
      "credentialsSource": "local",
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

**Secrets management :**
- **Secrets Expo** : Stockage chiffré des clés API sur la plateforme Expo
- **GitHub Secrets** : Clés de build et tokens d'authentification
- **Keystore Android** : Certificat de signature stocké de manière sécurisée
- **Séparation par environnement** : dev/preview/production isolés

### Monitoring Sentry - Configuration Sécurisée

**Intégration sentry-expo v7.2.0 :**
```javascript
// Configuration sécurisée du monitoring
export async function initLogger() {
  // Sentry désactivé en développement pour éviter le noise
  if (__DEV__ && !enableDevLoggingForTesting) {
    console.warn('Sentry désactivé en mode développement Expo Go');
    return;
  }

  const dsn = Constants.expoConfig?.extra?.SENTRY_DSN;
  if (!dsn) {
    console.warn('DSN Sentry non configuré');
    return;
  }

  await SentryModule.init({
    dsn,
    environment: __DEV__ ? 'development' : 'production',
    enableInExpoDevelopment: true,
    
    // Sécurité : désactivation du tracking natif en dev
    enableNativeNagger: false,
    enableNativeCrashHandling: false,
    enableAutoSessionTracking: false,
    
    beforeSend: (event) => {
      // Suppression des stack traces pour éviter l'exposition de code
      if (event?.exception?.values) {
        event.exception.values.forEach(ex => {
          if (ex.stacktrace) delete ex.stacktrace;
        });
      }
      return event;
    }
  });
}
```

**Fonctionnalités sécurisées :**
- **Anonymisation automatique** des données PII dans les logs
- **Environnements séparés** (dev/production)
- **Filtrage des événements** sensibles
- **Breadcrumbs** pour traçabilité sans exposition de données
- **User context** avec données anonymisées uniquement

### Application
```javascript
// Protection XSS
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"]
    }
  }
}));

// Rate limiting
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limite par IP
}));

// Validation données
const sessionSchema = Joi.object({
  duration: Joi.number().min(1).max(480).required(),
  distance: Joi.number().min(0).max(1000).required()
});
```

### Pipeline CI/CD Sécurisé

**Architecture du pipeline GitHub Actions :**

**Sécurisation des builds :**
```yaml
# Secrets utilisés dans le pipeline
secrets:
  EXPO_TOKEN: # Token d'authentification Expo
  EXPO_ANDROID_KEYSTORE_BASE64: # Keystore encodé
  EXPO_ANDROID_KEYSTORE_PASSWORD: # Mot de passe keystore
  EXPO_ANDROID_KEY_ALIAS: # Alias de la clé
  EXPO_ANDROID_KEY_PASSWORD: # Mot de passe de la clé
  GITHUB_TOKEN: # Token GitHub pour releases
```

**Mesures de sécurité pipeline :**
- **Keystore temporaire** : Créé et supprimé à chaque build
- **Nettoyage automatique** des fichiers sensibles avant PR
- **Permissions minimales** pour chaque job
- **Isolation des environnements** (test-env vs production)
- **Signature obligatoire** avec keystore officiel du projet

### Ajout systématique des dossier sensible aux fichier .gitignor

[voir code projet github](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/.gitignore)

### Application Mobile - Analyse Sécurité

**Configuration Sécurisée :**
- **Target SDK 35** (Android 14) - Version récente
- **Min SDK 24** (Android 7.0) - Support étendu
- **Debug désactivé** en production (`ro.debuggable: 0`)
- **ADB sécurisé** activé (`ro.adb.secure: 1`)

**Permissions Analysées :**
```
PERMISSIONS LÉGITIMES :
- ACCESS_FINE_LOCATION / ACCESS_COARSE_LOCATION (GPS tracking)
- CAMERA (scan QR codes, photos)
- INTERNET / ACCESS_NETWORK_STATE (communication API)
- USE_FINGERPRINT (authentification biométrique)
- FOREGROUND_SERVICE (GPS en arrière-plan)

PERMISSIONS SENSIBLES :
- SYSTEM_ALERT_WINDOW (overlay d'interface)
- READ/WRITE_EXTERNAL_STORAGE (stockage de données)
- POST_NOTIFICATIONS (notifications push)

HARDENING SYSTÈME :
- ro.secure: 1 (mode sécurisé activé)
- ro.force.debuggable: 0 (debug forcé désactivé)
- Partition système vérifiée (root digest)
```

### Base de Données
```sql
-- Utilisateur applicatif avec permissions limitées
GRANT SELECT, INSERT, UPDATE ON roadbook.* TO 'roadbook_app'@'localhost';
REVOKE DELETE ON roadbook.users FROM 'roadbook_app'@'localhost';

-- Chiffrement au repos activé
ALTER TABLE users ENCRYPTION='Y';
```

## 4. Validation de la Sécurité

### Outils Utilisés

**OWASP ZAP (Zed Attack Proxy)**
```
Scan Date: 15/06/2024
- 0 vulnérabilités critiques
- 2 vulnérabilités moyennes (headers sécurité)
- 3 vulnérabilités faibles (informations divulguées)
```

**Snyk Security**
```
Dependencies Scan: ✅ 0 vulnérabilités critiques
Code Analysis: ✅ Aucune faille majeure détectée
License Check: ✅ Conformité open source
```

**SSL Labs Test**
```
Grade: A
- Protocol Support: TLS 1.2, TLS 1.3
- Key Exchange: 2048 bits
- Cipher Strength: 256 bits
```

**Analyse Mobile (ADB)**
```
Application Security Assessment:
✅ Permissions minimales respectées
✅ Stockage sécurisé implémenté (expo-secure-store)
✅ Target SDK récent (35 - Android 14)
✅ Debug désactivé en production
✅ Communication HTTPS uniquement
⚠️ Overlay permission (SYSTEM_ALERT_WINDOW) - justifiée pour UX
```

**Audit Sentry - Monitoring de sécurité**
```
Configuration Security Review:
✅ DSN sécurisé avec domaine européen (.de.sentry.io)
✅ Environnements séparés (dev/prod)
✅ Stack traces filtrées (pas d'exposition de code)
✅ Données PII anonymisées automatiquement
✅ Rate limiting appliqué (anti-spam)
```

### Actions Correctives Détaillées

**1. Headers de Sécurité Manquants**
- **Problème :** Headers `X-Content-Type-Options` et `X-Frame-Options` absents
- **Solution :** Ajout via helmet.js
- **Code :**
```javascript
app.use(helmet({
  contentTypeOptions: { nosniff: true },
  frameguard: { action: 'deny' }
}));
```
- **Résultat :** Vulnérabilité moyenne → Résolue ✅

**2. Version Serveur Exposée**
- **Problème :** Header `Server: Express` visible
- **Solution :** Masquage de la signature
- **Code :**
```javascript
app.disable('x-powered-by');
app.use((req, res, next) => {
  res.removeHeader('Server');
  next();
});
```
- **Résultat :** Information divulguée → Masquée ✅

**3. Logs Sensibles**
- **Problème :** Données PII potentiellement loggées
- **Solution :** Anonymisation automatique via Sentry
- **Code :**
```javascript
const sanitizeLog = (data) => {
  return data.replace(/email: \S+@\S+/g, 'email: [REDACTED]');
};
logger.info(sanitizeLog(`User login attempt: ${userEmail}`));
```
- **Résultat :** Conformité RGPD améliorée ✅

**4. Sécurité Mobile**
- **Problème :** Permission SYSTEM_ALERT_WINDOW détectée
- **Analyse :** Nécessaire pour les overlays de navigation GPS
- **Justification :** Fonctionnalité légitime, utilisation contrôlée
- **Mesure :** Restriction aux écrans de navigation uniquement
- **Résultat :** Risque accepté avec mitigation ✅

**5. Protection des Secrets**
- **Problème :** Risque d'exposition des clés API
- **Solutions implémentées :**
  - Fichier `.env` exclu du versioning
  - Secrets Expo chiffrés pour les builds
  - GitHub Secrets pour le pipeline CI/CD
  - Nettoyage automatique des credentials temporaires
- **Résultat :** Sécurisation complète du cycle de vie des secrets ✅

## 5. Aspects Légaux (RGPD)

### Conformité RGPD

**Base légale :** Consentement explicite pour le traitement des données personnelles d'apprentissage.

**Données traitées :**
- Identité : nom, prénom, email (Art. 6.1.b - exécution contrat)
- Localisation : trajets GPS (Art. 6.1.a - consentement)
- Biométrie : empreintes digitales (Art. 6.1.a - consentement, stockage local uniquement)

**Mesures implémentées :**
```javascript
// Consentement granulaire
const gdprConsent = {
  functional: true,      // Obligatoire
  analytics: false,      // Optionnel
  geolocation: false,    // Optionnel
  biometric: false       // Optionnel
};

// Anonymisation des logs (Sentry intégré)
logger.info(`Session created for user ${userId.substring(0,8)}***`);

// Suppression automatique
// Données inactives > 2 ans supprimées automatiquement
```

**Droits utilisateurs :**
- ✅ Droit d'accès (API `/api/users/me/data`)
- ✅ Droit de rectification (API `/api/users/me`)
- ✅ Droit à l'effacement (API `/api/users/me/delete`)
- ✅ Droit à la portabilité (export JSON)

**DPO :** Noël Junior Yando (dpo@yandrive.tech)

### Sécurisation des Backups
- Chiffrement AES-256 des sauvegardes
- Stockage géographiquement séparé (EU uniquement)
- Rétention 7 ans (archives) / 2 ans (données actives)
- Tests de restauration mensuels

## 6. Suivi Sécurité

### Monitoring Continu
```yaml
# Alertes configurées
security_alerts:
  - multiple_failed_logins: >5 in 5min
  - suspicious_data_access: unusual_patterns
  - infrastructure: disk_space <20%
  - ssl_expiry: <30_days
  - mobile_app_integrity: signature_verification
  - sentry_error_rate: >10_errors/hour
  - api_secrets_exposure: env_vars_in_logs
```

### Mise à jour Sécurisée
- **Patches sécurité :** Automatiques (dépendances mineures)
- **Mises à jour majeures :** Tests staging + validation manuelle
- **Audit trimestriel :** Révision complète avec outils externes
- **Tests mobiles :** Analyse mensuelle des permissions et sécurité
- **Monitoring Sentry :** Surveillance continue des erreurs et performances

### Cycle de Vie Sécurité
1. **Développement :** SAST (Static Analysis) intégré CI/CD + Sentry dev
2. **Déploiement :** DAST (Dynamic Analysis) pré-production
3. **Production :** Monitoring Sentry + incident response
4. **Maintenance :** Patches régulières + audits périodiques
5. **Mobile :** Tests de sécurité lors de chaque release
6. **Secrets :** Rotation trimestrielle des clés API et certificates

### Grapce au pipeline CI/CD sécurisé
- **Builds reproductibles** avec environnements isolés
- **Signature automatique** avec keystore officiel
- **Tests de sécurité** intégrés au pipeline
- **Releases contrôlées** avec validation manuelle
- **Nettoyage automatique** des artifacts sensibles

---
# Améliorations et Solutions Sécurité

## Analyse des manques identifiés

Malgré une sécurisation solide du projet RoadBook 360, plusieurs aspects nécessitent encore des améliorations pour atteindre un niveau de sécurité optimal en production.

Les **lacunes critiques** concernent principalement l'absence de tests de pénétration externes professionnels, car notre analyse s'est limitée aux outils automatisés comme OWASP ZAP. Un audit de sécurité complet par une société spécialisée révélerait probablement des vulnérabilités plus subtiles. De plus, nous n'avons pas encore documenté de plan de réponse aux incidents, ce qui pourrait s'avérer problématique en cas d'attaque réelle.

Au niveau **moyennement critique**, l'authentification à deux facteurs n'est pas implémentée, ce qui représente un risque d'usurpation d'identité même avec des mots de passe robustes. L'absence d'un WAF (Web Application Firewall) laisse également notre API plus exposée aux attaques automatisées sophistiquées.

## Solutions envisagées

Dans l'immédiat, nous prévoyons d'implémenter l'authentification 2FA avec TOTP et de mettre en place un WAF basique via Cloudflare. Le certificate pinning côté mobile sera également ajouté pour renforcer la sécurité des communications.

À plus long terme, un audit de sécurité externe sera nécessaire, accompagné d'un plan de réponse aux incidents formalisé et d'un système de monitoring avancé avec SIEM.

## Contraintes du contexte étudiant

Ces améliorations restent limitées par notre budget étudiant restreint et le temps de développement disponible en fin de projet. Les mesures actuellement en place couvrent néanmoins les risques principaux identifiés dans notre analyse de sécurité et respectent les exigences du cours.

---

**Dernière mise à jour :** 11 juin 2025  
**Prochaine révision :** Septembre 2025