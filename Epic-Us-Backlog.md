# 📌 Backlog & User Stories – Projet RoadBook

---

## 1. Liste des utilisateurs

Lors de l’inscription sur la plateforme RoadBook, chaque utilisateur choisit son rôle parmi les profils disponibles. L’application couvre plusieurs types d’utilisateurs, chacun ayant des droits et fonctionnalités spécifiques.

- **Apprenti conducteur (Élève)**
  - Peut enregistrer ses sessions de conduite (manuellement ou automatiquement via géolocalisation).
  - Accède aux indicateurs de progression et feedback de son guide/moniteur.
  - Peut suivre des cours théoriques et pratiques disponibles sur la plateforme.

- **Guide / Mentor (Accompagnateur)**
  - Valide les sessions de conduite de l’apprenti qu’il accompagne.
  - Peut ajouter des commentaires et suggestions après chaque trajet.
  - Planifie les prochaines sorties et suit la progression de l’élève.

- **Moniteur d’auto-école**
  - Gère plusieurs élèves et suit leur progression pédagogique.
  - Valide les compétences acquises et fournit des recommandations.
  - Peut générer des rapports et attestations de suivi.

- **Administrateur**
  - Gère la plateforme en supervisant les comptes et rôles des utilisateurs.
  - Peut modérer les contenus et valider des partenariats.
  - A accès aux statistiques globales et aux paramètres avancés.

---

## 2. EPICs

Chaque EPIC regroupe une logique fonctionnelle principale du projet. Voici la liste des EPICs définies :

| **ID**  | **EPIC**                                      | **Description**  |
|---------|----------------------------------------------|----------------|
| EP001   | **Gestion Numérique du RoadBook**           | Digitalisation du carnet de suivi, enregistrement et validation des sessions. |
| EP002   | **Suivi Personnalisé & Notifications**      | Suivi du parcours d’apprentissage avec rappels et indicateurs de progression. |
| EP003   | **Ressources Pédagogiques**                 | Intégration de vidéos, fiches pratiques et tests interactifs. |
| EP004   | **Planification & Réservation**             | Gestion des créneaux d’apprentissage et synchronisation avec Google Calendar. |
| EP005   | **Support Administratif**                   | Automatisation des tâches liées au permis de conduire (documents, validation). |
| EP006   | **Chat & Assistance IA**                    | Plateforme de discussion et assistant IA pour un apprentissage interactif. |
| EP007   | **Marketplace & Publicité**                 | Espace d’achat et vente de services liés à l’auto-école. |

📌 **Chaque EPIC est accompagnée de maquettes illustrant l’expérience utilisateur.**

---

## 3. User Stories

📌 **Le backlog est hébergé sur [GitHub Projects](https://github.com/orgs/EphecLLN/projects/4/views/1).**  
Les User Stories sont organisées par EPIC et triées selon leur priorité et complexité.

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

---

### 📌 Tâches Techniques associées aux US

Avant implémentation, chaque US est découpée en tâches techniques :

- **Dépendances techniques** : API, DB, Librairies à utiliser.
- **Complexité/Durée estimée** : Aide à planifier et comparer avec l’effort réel.

Exemple :
```markdown
#### US004 - Indicateurs de Progression
📌 **Description :** Ajout d’un tableau de bord affichant les indicateurs de progression basés sur les sessions passées.

📌 **Dépendances :**  
- Connexion à la base de données des sessions.  
- Calcul des indicateurs de progression (ex: taux de réussite).  
- Affichage sous forme de graphiques et statistiques.

📌 **Tâches techniques :**  
1. **Backend** : Implémentation API pour récupérer les données des sessions.  
2. **Frontend** : Intégration des graphiques via Chart.js ou D3.js.  
3. **Tests** : Vérification du bon affichage et validation des calculs.

📌 **Critères d’acceptation :**  
- L’utilisateur peut voir ses progrès sous forme de graphiques.  
- Les indicateurs sont calculés dynamiquement en fonction des sessions validées.  
- Les erreurs sont gérées correctement (ex: absence de données).  
