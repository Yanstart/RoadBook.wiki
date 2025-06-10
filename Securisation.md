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
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Rapport de Sécurité - RoadBook 360</h1>
<h2>1. Analyse de Sécurité</h2>
<h3>Biens à Protéger</h3>
<ul>
<li><strong>Données personnelles</strong> : Profils utilisateurs, numéros de registre national</li>
<li><strong>Données de localisation</strong> : Trajets GPS, positions en temps réel</li>
<li><strong>Données d'apprentissage</strong> : Sessions de conduite, évaluations des compétences</li>
<li><strong>Authentification</strong> : Tokens JWT, mots de passe</li>
<li><strong>Infrastructure</strong> : Serveur backend, base de données</li>
</ul>
<h3>Menaces Identifiées et Risques</h3>

Menace | Impact | Probabilité | Risque
-- | -- | -- | --
Vol de données personnelles | Élevé | Moyen | Élevé
Injection SQL | Élevé | Faible | Moyen
Attaque XSS | Moyen | Moyen | Moyen
Usurpation d'identité | Élevé | Faible | Moyen
Déni de service (DoS) | Moyen | Moyen | Moyen
Accès non autorisé à l'API | Élevé | Faible | Moyen


<h3>Contre-mesures Implémentées</h3>
<p><strong>Authentification &amp; Autorisation :</strong></p>
<ul>
<li>JWT avec refresh tokens</li>
<li>Hashage bcrypt des mots de passe (salt rounds: 12)</li>
<li>Middleware d'autorisation par rôle</li>
<li>Sessions sécurisées avec expiration</li>
</ul>
<p><strong>Protection des données :</strong></p>
<ul>
<li>Chiffrement HTTPS obligatoire</li>
<li>Validation stricte des entrées (Joi/Yup)</li>
<li>Échappement automatique par React</li>
<li>Stockage sécurisé mobile (expo-secure-store)</li>
</ul>
<p><strong>Base de données :</strong></p>
<ul>
<li>ORM Prisma (protection contre SQL injection)</li>
<li>Accès restreint par VPN</li>
<li>Permissions utilisateur limitées</li>
<li>Backups chiffrés automatiques</li>
</ul>
<p><strong>Infrastructure :</strong></p>
<ul>
<li>Serveur durci (ports non essentiels fermés)</li>
<li>Rate limiting (express-rate-limit)</li>
<li>Logs de sécurité centralisés</li>
<li>Monitoring temps réel</li>
</ul>
<h3>Risques Résiduels</h3>
<ul>
<li><strong>Man-in-the-middle</strong> sur réseaux publics (limité par HTTPS)</li>
<li><strong>Attaques par force brute</strong> sophistiquées (limité par rate limiting)</li>
<li><strong>Compromission d'appareil mobile</strong> (protection par stockage sécurisé OS)</li>
</ul>
<h2>2. Sécurisation Technique</h2>
<h3>Serveur Backend</h3>
<pre><code class="language-bash"># Versions à jour
Node.js v18.17.0 (LTS)
Express.js v4.18.2
Prisma v5.2.0

# Hardening serveur
- Ports non essentiels fermés (seuls 80/443 ouverts)
- Fail2ban configuré
- Firewall UFW actif
- Headers sécurisés (helmet.js)
</code></pre>
<h3>Application</h3>
<pre><code class="language-javascript">// Protection XSS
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
</code></pre>
<h3>Base de Données</h3>
<pre><code class="language-sql">-- Utilisateur applicatif avec permissions limitées
GRANT SELECT, INSERT, UPDATE ON roadbook.* TO 'roadbook_app'@'localhost';
REVOKE DELETE ON roadbook.users FROM 'roadbook_app'@'localhost';

-- Chiffrement au repos activé
ALTER TABLE users ENCRYPTION='Y';
</code></pre>
<h2>3. Validation de la Sécurité</h2>
<h3>Outils Utilisés</h3>
<p><strong>OWASP ZAP (Zed Attack Proxy)</strong></p>
<pre><code>Scan Date: 15/06/2024
- 0 vulnérabilités critiques
- 2 vulnérabilités moyennes (headers sécurité)
- 3 vulnérabilités faibles (informations divulguées)
</code></pre>
<p><strong>Snyk Security</strong></p>
<pre><code>Dependencies Scan: ✅ 0 vulnérabilités critiques
Code Analysis: ✅ Aucune faille majeure détectée
License Check: ✅ Conformité open source
</code></pre>
<p><strong>SSL Labs Test</strong></p>
<pre><code>Grade: A
- Protocol Support: TLS 1.2, TLS 1.3
- Key Exchange: 2048 bits
- Cipher Strength: 256 bits
</code></pre>
<h3>Actions Correctives</h3>
<ol>
<li><strong>Headers manquants</strong> → Ajout de <code>X-Content-Type-Options</code> et <code>X-Frame-Options</code></li>
<li><strong>Version serveur exposée</strong> → Masquage de la signature Express</li>
<li><strong>Logs sensibles</strong> → Nettoyage automatique des données PII dans les logs</li>
</ol>
<h2>4. Aspects Légaux (RGPD)</h2>
<h3>Conformité RGPD</h3>
<p><strong>Base légale :</strong> Consentement explicite pour le traitement des données personnelles d'apprentissage.</p>
<p><strong>Données traitées :</strong></p>
<ul>
<li>Identité : nom, prénom, email (Art. 6.1.b - exécution contrat)</li>
<li>Localisation : trajets GPS (Art. 6.1.a - consentement)</li>
<li>Biométrie : aucune collecte</li>
</ul>
<p><strong>Mesures implémentées :</strong></p>
<pre><code class="language-javascript">// Consentement granulaire
const gdprConsent = {
  functional: true,      // Obligatoire
  analytics: false,      // Optionnel
  geolocation: false     // Optionnel
};

// Anonymisation des logs
logger.info(`Session created for user ${userId.substring(0,8)}***`);

// Suppression automatique
// Données inactives &gt; 2 ans supprimées automatiquement
</code></pre>
<p><strong>Droits utilisateurs :</strong></p>
<ul>
<li>✅ Droit d'accès (API <code>/api/users/me/data</code>)</li>
<li>✅ Droit de rectification (API <code>/api/users/me</code>)</li>
<li>✅ Droit à l'effacement (API <code>/api/users/me/delete</code>)</li>
<li>✅ Droit à la portabilité (export JSON)</li>
</ul>
<p><strong>DPO :</strong> Noël Junior Yando (dpo@yandrive.tech)</p>
<h3>Sécurisation des Backups</h3>
<ul>
<li>Chiffrement AES-256 des sauvegardes</li>
<li>Stockage géographiquement séparé (EU uniquement)</li>
<li>Rétention 7 ans (archives) / 2 ans (données actives)</li>
<li>Tests de restauration mensuels</li>
</ul>
<h2>5. Suivi Sécurité</h2>
<h3>Monitoring Continu</h3>
<pre><code class="language-yaml"># Alertes configurées
security_alerts:
  - multiple_failed_logins: &gt;5 in 5min
  - suspicious_data_access: unusual_patterns
  - infrastructure: disk_space &lt;20%
  - ssl_expiry: &lt;30_days
</code></pre>
<h3>Mise à jour Sécurisée</h3>
<ul>
<li><strong>Patches sécurité :</strong> Automatiques (dépendances mineures)</li>
<li><strong>Mises à jour majeures :</strong> Tests staging + validation manuelle</li>
<li><strong>Audit trimestriel :</strong> Révision complète avec outils externes</li>
</ul>
<h3>Cycle de Vie Sécurité</h3>
<ol>
<li><strong>Développement :</strong> SAST (Static Analysis) intégré CI/CD</li>
<li><strong>Déploiement :</strong> DAST (Dynamic Analysis) pré-production</li>
<li><strong>Production :</strong> Monitoring + incident response</li>
<li><strong>Maintenance :</strong> Patches régulières + audits périodiques</li>
</ol>
<hr>
</body></html>
</body>
</html>


