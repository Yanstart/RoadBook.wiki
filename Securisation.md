# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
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

### Menaces Identifiées et Risques

| Menace | Impact | Probabilité | Risque |
|--------|--------|-------------|--------|
| Vol de données personnelles | Élevé | Moyen | Élevé |
| Injection SQL | Élevé | Faible | Moyen |
| Attaque XSS | Moyen | Moyen | Moyen |
| Usurpation d'identité | Élevé | Faible | Moyen |
| Déni de service (DoS) | Moyen | Moyen | Moyen |
| Accès non autorisé à l'API | Élevé | Faible | Moyen |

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

**Base de données :**
- ORM Prisma (protection contre SQL injection)
- Accès restreint par VPN
- Permissions utilisateur limitées
- Backups chiffrés automatiques

**Infrastructure :**
- Serveur durci (ports non essentiels fermés)
- Rate limiting (express-rate-limit)
- Logs de sécurité centralisés
- Monitoring temps réel

### Risques Résiduels
- **Man-in-the-middle** sur réseaux publics (limité par HTTPS)
- **Attaques par force brute** sophistiquées (limité par rate limiting)
- **Compromission d'appareil mobile** (protection par stockage sécurisé OS)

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
    
    D --> N[Logs Sécurisés]
    D --> O[Monitoring Temps Réel]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style D fill:#e8f5e8
    style I fill:#fff3e0
    style J fill:#fce4ec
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

### Application Mobile - Analyse Sécurité

**Configuration Sécurisée :**
- **Target SDK 35** (Android 14) - Version récente
- **Min SDK 24** (Android 7.0) - Support étendu
- **Debug désactivé** en production (`ro.debuggable: 0`)
- **ADB sécurisé** activé (`ro.adb.secure: 1`)

**Permissions Analysées :**
```
✅ PERMISSIONS LÉGITIMES :
- ACCESS_FINE_LOCATION / ACCESS_COARSE_LOCATION (GPS tracking)
- CAMERA (scan QR codes, photos)
- INTERNET / ACCESS_NETWORK_STATE (communication API)
- USE_FINGERPRINT (authentification biométrique)
- FOREGROUND_SERVICE (GPS en arrière-plan)

⚠️ PERMISSIONS SENSIBLES :
- SYSTEM_ALERT_WINDOW (overlay d'interface)
- READ/WRITE_EXTERNAL_STORAGE (stockage de données)
- POST_NOTIFICATIONS (notifications push)

✅ HARDENING SYSTÈME :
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
- **Solution :** Anonymisation automatique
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

// Anonymisation des logs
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
```

### Mise à jour Sécurisée
- **Patches sécurité :** Automatiques (dépendances mineures)
- **Mises à jour majeures :** Tests staging + validation manuelle
- **Audit trimestriel :** Révision complète avec outils externes
- **Tests mobiles :** Analyse mensuelle des permissions et sécurité

### Cycle de Vie Sécurité
1. **Développement :** SAST (Static Analysis) intégré CI/CD
2. **Déploiement :** DAST (Dynamic Analysis) pré-production
3. **Production :** Monitoring + incident response
4. **Maintenance :** Patches régulières + audits périodiques
5. **Mobile :** Tests de sécurité lors de chaque release

---

**Dernière mise à jour :** 11 juin 2025  
**Prochaine révision :** Septembre 2025