# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests
Méthodologie globale
Notre stratégie de testing adopte une approche en pyramide avec plusieurs niveaux de tests pour garantir la qualité et la fiabilité de l'application RoadBook. Nous avons mis en place une méthodologie rigoureuse qui couvre différents aspects de l'application :

Tests unitaires : Forme la base de notre pyramide de tests, testant chaque fonction et composant de manière isolée
Tests d'intégration : Vérifient que les différents modules communiquent correctement entre eux
Tests de performance : S'assurent que les fonctionnalités critiques respectent les temps de réponse attendus
Tests end-to-end : 

Types de tests et technologies utilisées
Tests unitaires
Technologie : Jest + React Testing Library + React Native Testing Library
Justification : Jest est le framework de test standard pour les projets React/React Native, offrant un écosystème complet avec mocking, assertions et code coverage intégrés. React Testing Library nous permet de tester les composants de manière proche de l'utilisation réelle par l'utilisateur.
Tests d'intégration
Technologie : Jest + Axios Mock Adapter + AsyncStorage Mock
Justification : Utilisation de Jest avec des mocks sophistiqués pour simuler les interactions entre services (API, stockage local) sans dépendre d'infrastructures externes. Axios Mock Adapter permet de simuler précisément les réponses API.
Tests de performance
Technologie : Jest avec mesures de temps personnalisées
Justification : Jest couplé à des fonctions de mesure de performance nous permet de vérifier que les opérations critiques (cache, requêtes API) respectent les seuils de performance définis.
Tests end-to-end 
Base de données pour les tests
Nous utilisons plusieurs approches selon le type de test :

Tests unitaires : Mocks complets, aucune base de données réelle
Tests d'intégration : Base de données PostgreSQL dédiée aux tests, isolée de la production
Tests de performance : Données mockées pour garantir la reproductibilité des mesures

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Idem]


## 2.3 Tests end-to-end : Bilan 

[Idem] 

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_


## Maxime Bongartz
Je vais réaliser une batterie de tests unitaires pour tester ma page [`app/(tabs)/my-routes/stats.tsx`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/app/(tabs)/my-routes/stats.tsx). Pour cela, j'ai d'abord répertorié tous les cas d'utilisation dans un tableau avec le cas et son résultat attendu.

### Tableau useCase :

Catégorie | Description | Input (mockRoads et autres mocks) | Résultat attendu
-- | -- | -- | --
Rendu initial | Données vides | { roads: [] } | 0 min, 0 km, progress-bar visible, textes “Heures totales” et “Distance totale” visibles.
  | Données undefined | { roads: undefined } | 0 min, 0 km visibles.
  | Données null | { roads: null } | 0 min, 0 km visibles.
Calcul des statistiques | Données valides | [{ duration: 30, distance: 10 }, { duration: 45, distance: 15 }, { duration: 90, distance: 25 }] | Durée totale : 2h 45min (165 min), Distance : 50 km, progress-bar avec Progression: 50km.
  | Données avec valeurs manquantes | [{ duration: 30, distance: 10 }, { duration: null, distance: undefined }, { distance: 15 }, { duration: 45 }] | Durée totale : 1h 15min (30 + 45), Distance : 25 km (10 + 15).
  | Objets vides | [{}, {}, {}] | 0 min, 0 km.
Formatage de la durée | Minutes seulement | [{ duration: 45, distance: 10 }] | 45 min.
  | Heures exactes | [{ duration: 120, distance: 10 }] | 2h.
  | Heures + minutes | [{ duration: 150, distance: 10 }] | 2h 30min.
  | Durée zéro | [{ duration: 0, distance: 10 }] | 0 min.
Intégration des hooks | useTheme appelé | { roads: [] } | useTheme a été appelé.
  | useRouter appelé | { roads: [] } | useRouter a été appelé.
  | usePathname appelé | { roads: [] } | usePathname a été appelé.
  | useRoads appelé | { roads: [] } | useRoads a été appelé.
Gestion du swipe | Swipe gauche depuis /stats | Route actuelle : /my-routes/stats, translationX: -60 | Navigation vers /my-roads.
  | Swipe droite depuis /my-roads | Route actuelle : /my-routes/my-roads, translationX: 60 | Navigation vers /stats.
  | Swipe trop faible | Route actuelle : /my-routes/stats, translationX: 30 | Aucune navigation (push non appelé).

### Implémentation 
Ensuite, j'ai implémenté les tests sous forme de tests unitaires. Voici le lien direct vers ces tests : [`__tests__/uniTest/roadsStats.test.js`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/__tests__/uniTest/roadsStats.test.js).

### Bilan des tests
Ensuite, j'ai lancé les tests et voici les résultats :
```
__tests__\uniTest\roadsStats.test.js
  MyRoutes
    Rendu initial
      ✓ devrait rendre le composant correctement avec des données vides
      ✓ devrait rendre correctement avec des données undefined
      ✓ devrait rendre correctement avec des données null
  MyRoutes
    Calcul des statistiques
      ✓ devrait calculer correctement les totaux avec des données valides
      ✓ devrait gérer les valeurs manquantes dans les données
      ✓ devrait calculer correctement avec des objets vides
  MyRoutes
    Formatage de la durée
      ✓ devrait formater correctement les durées en minutes seulement
      ✓ devrait formater correctement les heures exactes
      ✓ devrait formater correctement les heures avec minutes
      ✓ devrait gérer la durée zéro
  MyRoutes
    Intégration des hooks
      ✓ devrait appeler useTheme pour récupérer les couleurs
      ✓ devrait appeler useRouter pour la navigation
      ✓ devrait appeler usePathname pour connaître la route actuelle
      ✓ devrait appeler useRoads pour récupérer les données
  MyRoutes
    Gestion du swipe
      ✓ devrait naviguer vers /my-roads en swipe gauche depuis /stats
      ✓ devrait naviguer vers /stats en swipe droite depuis /my-roads
      ✓ ne devrait pas naviguer si le swipe est trop faible
__tests__\uniTest\weatherService.test.ts
  Weather Service - Unit Tests
    Error Handling
      ✓ should log error when cleanCache fails
      ✓ should log error when findInCache fails
      ✓ should log error when addToCache fails
  Weather Service - Unit Tests
    Cache Management
      ✓ should clean cache by removing expired items
      ✓ should log error when a cache key references a non-existent item
      ✓ should log error when cache key references missing item in findInCache
      ✓ should find valid cache item matching criteria
      ✓ should not find cache item when distance is too far
      ✓ should add new item to cache and update keys
```
- Le code coverage pour mon fichier :

![image](https://github.com/user-attachments/assets/a215ccbb-0d26-4731-8559-039620c72905)

| File       | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|------------|---------|----------|---------|---------|-------------------|
| stats.tsx  | 100     | 100      | 100     | 100     |                   |

- % Stmts : représente le % d'instructions qui ont été testées
- % Branch : représente le % de branches conditionnelles (if/else, switch, opérateurs ternaires, etc.) qui ont été testées
- % Funcs : représente le % de fonctions définies dans le fichier qui ont été appelées/exécutées pendant les tests
- % Lines : représente le % de lignes de code qui ont été exécutées au moins une fois pendant les tests

### Conclusion
On peut voir que le fichier `stats.tsx` a été testé à 100 %, autant au niveau des instructions, des branches conditionnelles, des fonctions testées que de la proportion des lignes testées. Dans la section `Uncovered Line #s` on peut voir qu'aucune ligne n’a été oubliée.


## 4.2 Etudiant 2: Noël Junior Yando Fotso
# Stratégie de testing du module Profil

## Types de tests mis en place

### Tests unitaires
Les tests unitaires sont utilisés pour tester des fonctions et composants isolés, sans dépendances externes. Pour les fonctionnalités liées au profil, nous avons mis en place des tests unitaires pour vérifier :
- La création correcte des données pour l'upload d'image
- La détection des types MIME en fonction de l'extension de fichier
- La mise à jour de l'état utilisateur après changement de photo de profil

**Exemple** : `client/__tests__/uniTest/profileService.test.ts`

### Tests d'intégration
Les tests d'intégration vérifient que différents modules fonctionnent correctement ensemble. Pour le profil, nous testons l'intégration entre le service de profil côté client et l'API backend :
- La mise à jour de l'avatar de profil via l'API
- La gestion des erreurs API (taille d'image trop grande)
- La gestion des erreurs de connexion

**Exemple** : `client/__tests__/integration/profileService.integration.test.ts`

### Tests de performance
Nous avons également mis en place des tests de performance pour garantir que les opérations liées au profil s'exécutent dans un délai acceptable :
- Mise à jour de l'avatar du profil en moins de 500ms
- Mise à jour des informations du profil en moins de 300ms
- Gestion efficace des opérations concurrentes

**Exemple** : `client/__tests__/performance/profilePerformance.test.ts`

## Choix des outils de test

### Jest
Nous utilisons Jest comme framework de test principal pour tous nos types de tests. Jest offre un environnement de test complet avec des fonctionnalités de mocking puissantes, ce qui est essentiel pour isoler les composants lors des tests unitaires.

### React Testing Library
Pour les tests de composants UI liés au profil, nous utilisons React Testing Library en complément de Jest, permettant de tester les composants React d'une manière qui reflète l'utilisation réelle par les utilisateurs.

### Axios Mock Adapter
Pour simuler les appels API dans nos tests d'intégration, nous utilisons des mocks d'Axios qui nous permettent de contrôler les réponses simulées du serveur sans effectuer de véritables requêtes réseau.

## Base de données pour les tests

Pour nos tests, nous utilisons une base de données dédiée aux tests, distincte de l'environnement de production :

### Base de données de test
- **Type** : Base de données PostgreSQL dédiée aux tests
- **Configuration** : Définie dans les fichiers de configuration spécifiques aux tests
- **Initialisation** : La base de données de test est initialisée avec des données de test avant l'exécution des tests et nettoyée après

### TestContainers (pour les tests serveur)
Pour certains tests serveur qui nécessitent une base de données complète, nous utilisons TestContainers qui permet de créer dynamiquement des instances Docker de bases de données PostgreSQL isolées pour les tests.

## Pourquoi ces types de tests ?

1. **Tests unitaires** : Essentiels pour vérifier que chaque fonction ou composant fait exactement ce qu'il est censé faire de manière isolée.

2. **Tests d'intégration** : Nécessaires pour s'assurer que les différentes parties de l'application (frontend, API, backend) fonctionnent correctement ensemble, particulièrement important pour les fonctionnalités de profil qui impliquent des interactions avec le backend.

3. **Tests de performance** : Critiques pour l'expérience utilisateur, surtout pour les opérations comme le téléchargement de photos de profil qui peuvent être gourmandes en ressources.

Cette stratégie de test à plusieurs niveaux nous permet de détecter les problèmes à différentes étapes du développement et d'assurer la fiabilité des fonctionnalités liées au profil utilisateur.

## 4.3 Etudiant 3

## 4.4 Etudiant 4

