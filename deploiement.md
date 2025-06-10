<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Déploiement et Hébergement - RoadBook</h1>
<h2>1. Mise en Ligne de l'Application</h2>
<p>✅ <strong>Application déployée</strong> : https://roadbook-backend.onrender.com<br>
✅ <strong>Frontend accessible</strong> : Interface web responsive fonctionnelle<br>
✅ <strong>API opérationnelle</strong> : Endpoints documentés et testables</p>
<h2>2. Choix d'Hébergement et Justification</h2>
<h3>Approche Initiale vs Solution Retenue</h3>
<p><strong>Plan initial : Docker auto-hébergé</strong></p>
<pre><code>Problèmes rencontrés :
❌ Pas d'IP publique disponible
❌ Pas de serveur dédié 24/7
❌ Complexité infrastructure pour un POC
</code></pre>
<p><strong>Solution adoptée : Cloud PaaS</strong></p>
<pre><code>✅ Render.com (backend)
✅ Supabase (base de données PostgreSQL)
✅ nous avons une app mobile (apk)
</code></pre>
<h3>Comparatif des Solutions</h3>

Critère | Docker Auto-hébergé | Render + Supabase
-- | -- | --
Coût | ~50€/mois (VPS) | 0€ (tier gratuit)
Complexité | Élevée | Faible
Disponibilité | Dépendante réseau local | 99.9% SLA
Scalabilité | Manuelle | Automatique
Maintenance | Complète | Gérée


<h2>3. Configuration d'Hébergement</h2>
<h3>Render.com (Backend)</h3>
<pre><code class="language-yaml">Service Type: Web Service
Runtime: Node.js 18
Instance: Free tier (512MB RAM, 0.1 CPU)
Region: Oregon (US-West)
Auto-deploy: Activé sur main branch
Health Check: /api/health
</code></pre>
<p><strong>Avantages Render :</strong></p>
<ul>
<li>Déploiement Git automatique</li>
<li>HTTPS gratuit</li>
<li>Logs centralisés</li>
<li>Variables d'environnement sécurisées</li>
</ul>
<h3>Supabase (Base de Données)</h3>
<pre><code class="language-yaml">Database: PostgreSQL 14
Storage: 500MB (gratuit)
Connections: 100 simultanées
Backup: Automatique quotidien
Region: EU-West (Dublin)
</code></pre>
<p><strong>Avantages Supabase :</strong></p>
<ul>
<li>PostgreSQL managed</li>
<li>Interface d'administration</li>
<li>API REST auto-générée</li>
<li>Conformité RGPD (serveurs EU)</li>
</ul>
<h2>4. Configuration Serveur</h2>
<h3>Variables d'Environnement</h3>
<pre><code class="language-bash"># Base de données
DATABASE_URL=postgresql://user:pass@db.supabase.co:5432/postgres

# Authentification
JWT_SECRET=******************
JWT_EXPIRES_IN=24h
REFRESH_TOKEN_SECRET=******************

# API externes
OPENWEATHER_API_KEY=******************
GEMINI_API_KEY=******************

# Configuration
NODE_ENV=production
PORT=10000
CORS_ORIGIN=https://roadbook-app.netlify.app
</code></pre>
<h3>Justification Configuration</h3>
<ul>
<li><strong>RAM 512MB</strong> : Suffisant pour API Node.js légère</li>
<li><strong>PostgreSQL</strong> : Base relationnelle pour intégrité données</li>
<li><strong>HTTPS obligatoire</strong> : Sécurité et conformité</li>
<li><strong>EU Region</strong> : Conformité RGPD</li>
</ul>
<h2>5. Processus de Déploiement</h2>
<h3>Déploiement Manuel Actuel</h3>
<pre><code class="language-bash"># 1. Push sur GitHub
git push origin main

# 2. Auto-déploiement Render (webhook GitHub)
# - Build automatique
# - Tests (si configurés)
# - Mise en production

# 3. Vérification
curl https://roadbook-backend.onrender.com/api/health
</code></pre>
<h3>Étapes de Déploiement</h3>
<ol>
<li><strong>Build</strong> : <code>npm run build</code> (TypeScript → JavaScript)</li>
<li><strong>Dependencies</strong> : <code>npm ci --production</code></li>
<li><strong>Database</strong> : Migrations Prisma automatiques</li>
<li><strong>Start</strong> : <code>npm start</code> (PM2 en production)</li>
<li><strong>Health Check</strong> : Vérification endpoint <code>/api/health</code></li>
</ol>
<h2>6. CI/CD Prévu (À implémenter)</h2>
<h3>Pipeline GitHub Actions</h3>
<pre><code class="language-yaml">name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test
      
  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Render
        run: curl -X POST ${{ secrets.RENDER_WEBHOOK }}
        
  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Netlify
        run: npm run deploy
</code></pre>
<h3>Automatisation Complète</h3>
<p><strong>Trigger :</strong> Merge sur <code>main</code><br>
<strong>Actions automatiques :</strong></p>
<ol>
<li>Tests unitaires et intégration</li>
<li>Build et validation</li>
<li>Déploiement backend (Render)</li>
<li>Déploiement frontend (Netlify)</li>
<li>Tests smoke post-déploiement</li>
<li>Notification équipe (Slack/Discord)</li>
</ol>
<h3>Stratégie de Rollback</h3>
<pre><code class="language-bash"># Rollback automatique si health check échoue
if ! curl -f https://roadbook-backend.onrender.com/api/health; then
  # Rollback vers version précédente
  render rollback --service=roadbook-backend
fi
</code></pre>
<h2>7. Monitoring et Observabilité</h2>
<h3>Logs et Métriques</h3>
<ul>
<li><strong>Render Logs</strong> : Centralisation automatique</li>
<li><strong>Supabase Metrics</strong> : Dashboard intégré</li>
<li><strong>Uptime Monitoring</strong> : UptimeRobot (gratuit)</li>
<li><strong>Error Tracking</strong> : Sentry (intégration prévue)</li>
</ul>
<h3>Alertes Configurées</h3>
<pre><code>✅ Service down (&gt;5min) → Email
✅ Database connections &gt;80% → Slack
✅ Response time &gt;2s → Dashboard
✅ SSL expiration &lt;30 days → Email
</code></pre>
<h2>8. Coûts et Évolutivité</h2>
<h3>Coût Actuel : 0€/mois</h3>
<ul>
<li>Render Free Tier : 750h/mois</li>
<li>Supabase Free : 500MB + 100 connexions</li>
<li>Domaine : Subdomain render gratuit</li>
</ul>
<h3>Évolution Tarifaire Prévue</h3>
<pre><code>Render Pro (25$/mois) : RAM 2GB, SLA 99.9%
Supabase Pro (25$/mois) : 8GB, 500 connexions
CDN Cloudflare : Gratuit
Total Production : ~50$/mois
</code></pre>
<h3>Scalabilité</h3>
<ul>
<li><strong>Horizontal</strong> : Load balancer Render</li>
<li><strong>Database</strong> : Connection pooling + read replicas</li>
<li><strong>Cache</strong> : Redis layer (Render Redis)</li>
<li><strong>CDN</strong> : Assets statiques Cloudflare</li>
</ul>
<hr>
<p><strong>Résultat</strong> : Déploiement réussi avec infrastructure cloud professionnelle à coût zéro pour le POC, évolutive vers production avec budget maîtrisé.</p></body></html><!--EndFragment-->
</body>
</html>