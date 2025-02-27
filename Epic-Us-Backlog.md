```markdown
# 📌 Backlog & User Stories – Projet RoadBook

---

## 1. Liste des utilisateurs

Lors de l’inscription sur la plateforme RoadBook, chaque utilisateur choisit son rôle parmi les profils disponibles. L’application couvre plusieurs types d’utilisateurs, chacun ayant des droits et fonctionnalités spécifiques adaptés à ses besoins.

### **Apprenti conducteur (Élève)**
- Peut enregistrer ses sessions de conduite (manuellement ou automatiquement via géolocalisation) pour un suivi précis de sa formation.
- Accède aux indicateurs de progression et reçoit des retours personnalisés de son guide ou moniteur sur les compétences acquises et à améliorer.
- Peut suivre des cours théoriques et pratiques disponibles sur la plateforme pour compléter son apprentissage en toute autonomie.
- Peut consulter son RoadBook numérique et télécharger ses attestations et rapports de progression.

### **Guide / Mentor (Accompagnateur)**
- Valide les sessions de conduite de l’apprenti qu’il accompagne et peut ajouter des commentaires détaillés après chaque trajet.
- Peut planifier les prochaines sorties en fonction de la progression de l’élève et lui proposer des axes d’amélioration.
- Dispose d’un accès dédié à la plateforme pour voir le journal des sessions, noter les points positifs et indiquer les aspects à retravailler.

### **Moniteur d’auto-école**
- Gère plusieurs élèves et suit leur progression pédagogique via un tableau de bord détaillé.
- Valide les compétences acquises et fournit des recommandations adaptées à chaque apprenti en fonction de ses performances.
- Peut générer des rapports et attestations de suivi conformes aux exigences administratives.
- Planifie et assigne des sessions de conduite en tenant compte des créneaux disponibles et des besoins spécifiques des élèves.

### **Administrateur**
- Gère la plateforme en supervisant les comptes, rôles et autorisations des utilisateurs.
- Peut modérer les contenus, approuver ou supprimer des discussions et valider des partenariats avec des auto-écoles.
- A accès aux statistiques globales et aux paramètres avancés pour optimiser l’expérience utilisateur et assurer la conformité aux réglementations en vigueur.

---

## 2. EPICs

Chaque EPIC regroupe une logique fonctionnelle principale du projet.

| **ID**  | **EPIC**                                      | **Description**  |
|---------|----------------------------------------------|----------------|
| EP001   | **Gestion Numérique du RoadBook**           | Digitalisation du carnet de suivi, enregistrement et validation des sessions. Assure la conformité avec les réglementations et permet une consultation simplifiée des trajets passés. |
| EP002   | **Suivi Personnalisé & Notifications**      | Suivi du parcours d’apprentissage avec rappels intelligents, indicateurs de progression et analyse des performances pour offrir une expérience d’apprentissage optimale. |
| EP003   | **Ressources Pédagogiques**                 | Intégration de vidéos, fiches pratiques et tests interactifs pour renforcer les compétences des élèves en dehors des sessions de conduite. |
| EP004   | **Planification & Réservation**             | Gestion des créneaux d’apprentissage et synchronisation avec Google Calendar, simplifiant l’organisation des séances de conduite pour les élèves et les moniteurs. |
| EP005   | **Support Administratif**                   | Automatisation des tâches administratives liées au permis de conduire (génération de documents, suivi de dossiers, gestion des attestations, etc.). |
| EP006   | **Chat & Assistance IA**                    | Plateforme de discussion entre élèves et moniteurs avec intégration d’un assistant IA capable de répondre aux questions et d’orienter les utilisateurs. |
| EP007   | **Marketplace & Publicité**                 | Espace d’achat et vente de services liés à l’auto-école : location de véhicules, formations avancées, équipements de conduite, etc. |

📌 **Chaque EPIC est accompagnée de maquettes illustrant l’expérience utilisateur.**

---

## 3. User Stories

📌 **Le backlog est hébergé sur GitHub Projects.**

| **ID**   | **User Story** | **EPIC** | **Urgence** |
|---------|---------------|----------|------------|
| US001   | _En tant qu'apprenti, je veux enregistrer mes sessions automatiquement via GPS afin d’éviter les erreurs manuelles._ | EP001 | Haute |
| US002   | _En tant qu'apprenti, je veux une auto-évaluation et validation de mes compétences afin d’identifier mes axes d’amélioration._ | EP001 | Moyenne |
| US003   | _En tant qu’utilisateur, je veux recevoir des rappels pour mes sessions à venir afin de ne pas oublier mes entraînements._ | EP002 | Haute |
| US004   | _En tant qu’apprenti, je veux voir mes indicateurs de progression afin de suivre mon évolution._ | EP002 | Moyenne |
| US005   | _En tant qu’utilisateur, je veux accéder à un catalogue de cours et vidéos interactifs pour approfondir mes connaissances._ | EP003 | Moyenne |
| US006   | _En tant qu’apprenti, je veux pouvoir réserver des séances de conduite avec mon guide via un calendrier intégré._ | EP004 | Haute |
| US007   | _En tant qu'administrateur, je veux générer automatiquement des documents administratifs pour simplifier la gestion._ | EP005 | Moyenne |
| US008   | _En tant qu’utilisateur, je veux pouvoir discuter avec une IA qui répond à mes questions sur le permis._ | EP006 | Moyenne |
| US009   | _En tant qu’apprenti, je veux un assistant IA qui me donne des conseils personnalisés en fonction de mes progrès._ | EP006 | Moyenne |
| US010   | _En tant qu’utilisateur, je veux une marketplace où je peux acheter des services de formation ou des équipements de conduite._ | EP007 | Basse |

---

### 📌 Structure d’une User Story détaillée

Chaque User Story suit une structure rigoureuse :

- **Nom correct** : "En tant que …, je souhaite… afin de…"
- **Code unique** : Chaque US possède un identifiant unique pour le tri par priorité.
- **Valeur pour le client** : Pourquoi cette fonctionnalité est importante.
- **Description détaillée** : Comprend une explication complète et des maquettes.
- **Découpe claire** : Chaque US est implémentable en **1 journée max**.
- **Dépendances & liens** : Référence aux autres US qui doivent être faites avant/après.
- **Critères d’acceptation** :
  - Given (Condition préalable)
  - When (Action réalisée)
  - Then (Résultat attendu)
  - **Cas d’erreur** à prévoir

📌 **Mise à jour continue :** Ce document évoluera en fonction des tests et retours utilisateurs pour optimiser la plateforme RoadBook.
```

