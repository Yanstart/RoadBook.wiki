# Analyse des besoins – Projet RoadBook

## 1. Description du Client

### 1.1 Présentation du client

**YanDrive Technologies** est une jeune entreprise innovante fondée par **Noël Junior Yando**, spécialisée dans la transformation digitale. Étudiant et passionné par les solutions numériques, Noël Junior possède une expertise en technologies web et mobiles ainsi qu'une connaissance approfondie du domaine de la conduite.

L'entreprise se positionne comme précurseur dans la modernisation d'outils traditionnels tels que le RoadBook papier des apprentis conducteurs belges, en les intégrant dans des plateformes numériques interactives. YanDrive cherche à combler un vide dans le marché de l'apprentissage de la conduite et de l'écosystème automobile belge, estimé à 150 millions d'euros pour la formation et 11 milliards d'euros pour le secteur automobile global.

### 1.2 Contacts avec le client

#### 1.2.1 Organisation des interactions avec le client

Nous organisons des interactions régulières avec le booard de YanDrive selon le planning suivant:

- **Réunion de lancement** (semaine 1): Présentation détaillée de la vision et validation des objectifs du POC
- **Revues de sprint** (toutes les 2-3 semaines): Présentation des fonctionnalités développées et recueil de feedback
- **Points intermédiaires** (au besoin): Sessions courtes (30 min) pour clarifier des aspects spécifiques ou valider des maquettes
- **Communication asynchrone**: Un canal dédié (discord) pour questions rapides et partage de documents
- **Démonstration finale**: Présentation du POC complet avec scénarios d'utilisation

Le client, conseil d'administration de Yandrive (qui represente les potentiels utilisateurs qui seraient ses clients à lui même) sera impliqué dans les cérémonies Scrum clés (revues de sprint) pour valider les développements et ajuster les priorités si nécessaire.

#### 1.2.2 Compte-rendu des contacts avec le client

| Date | Éléments discutés | Feedback du client |
|------|-------------------|-------------------|
| *À remplir en se basant sur l'historique des messages discord* | * documenter les  interactions pertinzntes* | *documenter les  interactions pertinantes* |

## Parcours Utilisateur Apprenti conducteur dans Roadbook

![image](https://github.com/user-attachments/assets/ab839e08-2898-4b96-a8a9-d1c3fadaaaed)


## 2. Description du Projet

### 2.1 Contexte

En Belgique, le **RoadBook** est un carnet obligatoire qui accompagne l'apprenti conducteur tout au long de sa formation. Ce document permet de suivre la progression de l'apprenti, d'enregistrer ses heures de conduite et de valider l'acquisition des compétences nécessaires à l'obtention du permis de conduire.

Actuellement, ce carnet existe principalement au format papier, avec des signatures et notes manuscrites. Ce processus archaïque engendre des pertes de temps, un manque de suivi efficace et ne répond pas aux attentes des jeunes conducteurs habitués aux solutions numériques. Par ailleurs, le parcours du conducteur (de l'apprentissage au permis, puis à la vie d'automobiliste) reste fragmenté: aucune plateforme ne centralise l'ensemble des informations et services liés à la conduite.

Chaque année en Belgique, plus de 100 000 nouveaux conducteurs entament leur formation. Pourtant, aucune solution numérique globale n'existe pour connecter la phase d'apprentissage à l'ensemble de l'écosystème automobile.

### 2.2 Description du besoin

Le besoin actuel des apprenants conducteurs et de leurs guides (parents/moniteurs) est d'avoir un outil moderne permettant de:

- **Remplacer le carnet papier** actuel par un système numérique fiable, reconnu par les autorités
- **Simplifier le suivi des sessions de conduite** (date, durée, trajet, compétences travaillées)
- **Faciliter la communication** entre l'apprenti et son guide/moniteur
- **Visualiser la progression** dans l'acquisition des compétences requises
- **Accéder à des ressources pédagogiques** adaptées à chaque stade de l'apprentissage
- **Préparer efficacement l'examen pratique** du permis de conduire

Actuellement, les apprentis et guides gèrent ce processus via le RoadBook papier, qui doit être rempli manuellement après chaque session, signé par les deux parties, et présenté lors de l'examen pratique. Ce système manuel présente plusieurs inconvénients:
- Risque de perte ou détérioration du document
- Difficulté à visualiser la progression globale
- Impossibilité de lier les trajets réels aux compétences travaillées
- Absence de suggestions personnalisées selon les points faibles
- Manque d'accès à une communauté d'entraide

### 2.3 Solution imaginée avec le client

La solution envisagée est une **plateforme numérique complète** appelée **RoadBook** qui accompagne l'utilisateur à travers toutes les étapes de sa vie d'automobiliste, depuis sa première leçon de conduite jusqu'à l'après-permis.

La plateforme s'articulera autour de cinq piliers fondamentaux:

1. **L'apprentissage augmenté**
   - Digitalisation complète du RoadBook officiel
   - Géolocalisation et enregistrement automatique des trajets
   - Évaluation interactive des compétences avec feedback instantané
   - Ressources pédagogiques adaptées à chaque étape

2. **La communauté de conduite**
   - Mise en relation d'apprentis et de mentors expérimentés
   - Partage d'expériences, de conseils et de bonnes pratiques
   - Échanges de vidéos de conduite avec analyse
   - Création d'une communauté d'entraide

3. **L'assistance**
   - Suivi personnalisé de la progression avec indicateurs clairs
   - Système de rappels intelligents 
   - Recommandations de trajets adaptés au niveau de l'apprenant
   - IA d'analyse de conduite pour suggestions d'amélioration (futur)

4. **La marketplace automobile**
   - Cours et services liés à l'apprentissage
   - Accessoires et équipements pour véhicules
   - Plaques personnalisées et customisation
   - Mise en relation avec des professionnels

5. **L'expérience sociale**
   - Partage de découvertes automobiles
   - Défis et objectifs d'apprentissage gamifiés
   - Reconnaissance des "connaisseurs" via badges
   - Création d'un réseau social centré sur l'automobile

[Maquettes préliminaires:](https://www.figma.com/design/8y0LndZv5cMLilWEWpsTZp/RoadBook?node-id=3-10&p=f&t=a31U4aBC27oFcyKF-0)
*Des wireframes et maquettes ont été produits pour illustrer les principaux écrans:*
- Tableau de bord de l'apprenti
- Interface d'enregistrement de session
- Page d'évaluation des compétences
- Vue du carnet digital complet
- Interface communautaire

### 2.4 Objectif / valeur ajoutée du projet pour le client

Ce projet permettra à YanDrive Technologies de:

1. **Se positionner en précurseur** sur un marché inexploité des 100 000+ nouveaux conducteurs annuels en Belgique
2. **Créer un ecosystème digital complet** autour de l'apprentissage de la conduite, captant les utilisateurs dès le début de leur parcours automobile
3. **Générer plusieurs sources de revenus** via un modèle freemium pour les apprentis, des services pour auto-écoles, des commissions sur la marketplace, et des partenariats avec le secteur automobile
4. **Constituer une base de données précieuse** sur les comportements d'apprentissage et les habitudes des jeunes conducteurs (dans le respect du RGPD)
5. **Établir des partenariats stratégiques** avec des auto-écoles, assureurs, et autres acteurs du secteur automobile

Pour les utilisateurs, la valeur ajoutée est considérable:
- **Gain de temps** et simplification administrative
- **Meilleur suivi pédagogique** avec feedback immédiat
- **Apprentissage personnalisé** et adapté à leur rythme
- **Communauté de soutien** pour partager expériences et conseils
- **Centralisation des services** liés à l'automobile en un point unique

### 2.5 Contraintes

#### Contraintes techniques
- Développement d'un POC fonctionnel en 3 mois
- Priorité à une application web responsive plutôt qu'une app mobile native
- Technologies simples d'apprentissage mais évolutives (stack JavaScript/TypeScript)
- Optimisation pour différents appareils (desktop, tablette, smartphone)
- Intégration d'API tierces pour la géolocalisation et la cartographie
- Architecture modulaire facilitant l'ajout ultérieur de fonctionnalités

#### Contraintes légales et réglementaires
- Conformité au RGPD pour la gestion des données personnelles
- Format du carnet digital conforme aux exigences administratives belges
- Sécurisation des données des utilisateurs
- Considérations d'accessibilité (consentement parental pour mineurs)
- Support multilingue envisagé (français initialement, néerlandais à terme)

#### Contraintes de temps et de ressources
- Équipe de 6 étudiants aux compétences hétérogènes
- Délai de 3 mois incluant conception, développement et tests
- Budget limité impliquant l'utilisation de solutions open-source
- Étudiants ayant d'autres engagements académiques en parallèle

### 2.6 Alternatives existantes

Notre analyse du marché belge et international montre qu'il n'existe actuellement pas de solution complète répondant au besoin identifié:

#### Applications existantes et leurs limites:

| Solution | Forces | Faiblesses | Différenciation de RoadBook 360 |
|----------|--------|------------|--------------------------------|
| Carnets de suivi papier traditionnels | Format officiel reconnu | Pas d'analyse de données, risque de perte, suivi manuel | Numérisation complète, analyse automatique, géolocalisation |
| Applications génériques de suivi d'apprentissage | Organisation des sessions | Non spécifiques à la conduite, pas de reconnaissance officielle | Adapté aux exigences belges spécifiques, contenu pédagogique spécialisé |
| Applications d'auto-écoles propriétaires | Suivi pédagogique | Limitées aux clients de l'auto-école spécifique | Solution universelle, compatible avec toutes les filières (auto-école, libre, mixte) |
| Plateformes communautaires d'automobilistes | Partage d'expériences | Pas d'intégration avec le processus d'apprentissage | Intégration complète du parcours, de l'apprentissage à la vie d'automobiliste |

**Avantage concurrentiel de RoadBook :**
La force unique de notre solution est l'intégration de l'ensemble du parcours conducteur en une plateforme cohérente, combinant aspects administratifs (carnet), pédagogiques (apprentissage), communautaires (entraide) et commerciaux (marketplace). Cette approche holistique n'existe actuellement sur aucune autre plateforme en Belgique ou en Europe.

### 2.7 Objectifs long terme de ce projet

Le développement de RoadBook  s'inscrit dans une stratégie de croissance en trois phases:

#### Phase 1: Proof of Concept (3 mois - projet actuel)
- Développement des modules prioritaires
- Tests avec un groupe restreint d'utilisateurs
- Démonstration de la faisabilité et de la valeur du concept

#### Phase 2: Produit Minimum Viable (6 mois post-POC) hors cadre scolaire
- Développement complet des fonctionnalités cœur
- Lancement beta avec des auto-écoles partenaires
- Intégration des retours utilisateurs
- Mise en place de la structure commerciale

#### Phase 3: Déploiement Commercial (12 mois) hors cadre scolaire
- Lancement officiel sur tout le territoire belge
- Expansion des fonctionnalités communautaires et marketplace
- Développement de partenariats stratégiques
- Préparation à l'expansion internationale (pays limitrophes)

**Modèle économique envisagé:** à penser le moment venu comme tout ce qui suit...
1. **Freemium pour apprentis**
   - Version gratuite: fonctionnalités de base
   - Version premium: fonctionnalités avancées, ressources exclusives

2. **Services pour auto-écoles**
   - Tableau de bord professionnel
   - Outils de gestion des élèves
   - Analytics et rapports

3. **Marketplace**
   - Commission sur ventes de produits/services
   - Promotion d'offres sponsorisées
   - Placements privilégiés pour vendeurs

4. **Partenariats**
   - Collaboration avec assureurs (offres jeunes conducteurs)
   - Partenariats avec constructeurs et concessionnaires
   - Accords avec les administrations concernées

**Suivi et maintenance:**
- Maintenance corrective et évolutive après le POC
- Équipe de développement dédiée prenant le relais
- Mises à jour régulières basées sur les retours utilisateurs
- Scalabilité technique pour supporter la croissance

### 2.8 Présentation des principes de conception UI et du Design

La conception de l'interface utilisateur de RoadBook suivra les principes fondamentaux de l'UX/UI moderne, adaptés aux contraintes et objectifs du projet:

#### Principes directeurs
- **Simplicité et intuitivité**: Interface épurée où chaque élément a un rôle clair
- **Consistance**: Patterns d'interaction uniformes à travers l'application
- **Feedback immédiat**: Retour visuel suite aux actions de l'utilisateur
- **Accessibilité**: Design utilisable par tous, y compris utilisateurs moins technophiles
- **Adaptabilité**: Approche "mobile-first" avec responsive design

#### Style visuel
- **Palette de couleurs**: Teintes professionnelles avec accents inspirés de la route
  - Bleu profond (#1E3A8A) pour la confiance et le sérieux
  - Vert (#10B981) pour les succès et validations
  - Orange (#F59E0B) pour les alertes et points d'attention
  - Tons neutres pour le fond (blanc, gris clair)

- **Typographie**:
  - Police sans-serif moderne (Inter ou Roboto) pour la lisibilité
  - Hiérarchie typographique claire avec 3-4 tailles distinctes
  - Contraste suffisant pour garantir la lisibilité sur tous les appareils

- **Iconographie**:
  - Ensemble cohérent d'icônes simples et reconnaissables
  - Style linéaire avec options de remplissage pour les états actifs
  - Métaphores visuelles intuitives liées à la conduite et l'apprentissage

#### Parcours utilisateurs clés
Nous concevrons des interfaces spécifiques pour chaque profil d'utilisateur:

1. **Apprenti conducteur**:
   - Tableau de bord principal montrant la progression globale
   - Interface de démarrage/fin de session avec géolocalisation
   - Vue des compétences à acquérir avec statut
   - Accès aux ressources pédagogiques recommandées

2. **Guide/Mentor**:
   - Vue synthétique des apprentis suivis
   - Interface de validation des sessions et compétences
   - Outil de feedback et commentaires
   - Calendrier partagé des sessions à venir

3. **Moniteur d'auto-école**:
   - Interface professionnelle de gestion multi-élèves
   - Outils d'évaluation et suivi pédagogique
   - Génération de rapports et statistiques

#### Prototypes et wireframes
Des wireframes et maquettes seront réalisés pour les écrans principaux en utilisant un outil comme Figma. Ces visuels seront présentés et validés avec le client avant le développement pour garantir l'alignement avec ses attentes.

Les prototypes se concentreront sur les parcours utilisateurs les plus critiques:
- Création de compte et onboarding
- Enregistrement d'une session de conduite
- Validation de compétences
- Consultation du tableau de bord
- Interaction avec la communauté

Cette approche méthodique de la conception UI/UX garantira que le POC, malgré ses contraintes de temps, offrira une expérience utilisateur convaincante et professionnelle, essentielle pour démontrer le potentiel de la solution complète.