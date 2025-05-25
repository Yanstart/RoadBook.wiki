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

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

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
Je vais réaliser une batterie de tests unitaires pour tester ma page [`app/(tabs)/my-routes/stats.tsx`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/app/(tabs)/my-routes/stats.tsx). Pour faire ça, j'ai d'abord répertorié tous les cas d'utilisations dans un tableau avec le cas et sont résultat attendu. 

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
Ensuite j'ai implémenté les tests sous forme de tests unitaires, voici le liens dans le code vers ces tests : [`__tests__/uniTest/roadsStats.test.js`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/__tests__/uniTest/roadsStats.test.js) 
 
### Bilan des tests
Ensuite j'ai lancé les tests et voici les résultats :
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

| File       | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|------------|---------|----------|---------|---------|-------------------|
| stats.tsx  | 100     | 100      | 100     | 100     |                   |

<br>![image](https://github.com/user-attachments/assets/a215ccbb-0d26-4731-8559-039620c72905)

- % Stmts : représente le % d'instructions qui ont été testées
- % Branch : représente le % de branches conditionnelles (if/else, switch, opérateurs ternaires, etc.) qui ont été testées
- % Funcs : représente le % de fonctions définies dans le fichier qui ont été appelées/exécutées pendant les tests
- % Lines : représente le % de lignes de code qui ont été exécutées au moins une fois pendant les tests

### Conclusion
On peut voir que le fichier stats.tsx à été testé à 100% autant au niveau des instructions, des branches conditionnelles, des fonctions testées et de la proportion des lignes testées. On peut voir qu'aucunes lignes n'ont pas été testées dans la section `Uncovered Line #s`

---

### Tableau input/résultat attendu
- tableau : 
- explication du code


## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4

