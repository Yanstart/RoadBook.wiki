Nom | Pseudo Github | description | US personnelle implémentée  
--- | ------------- | ---------------------- | ---------------------------  
Ozcelik Baris | baris-ux | [création d'un onglet communauté et chat] | [[Lien US](https://github.com/Yanstart/RoadBook/issues/37)]  
Jacobs Alexis | ajkll | Géolocalisation & Enregistrement automatique | [lien us sur GitHub](https://github.com/users/Yanstart/projects/1/views/2?pane=issue&itemId=97554275&issue=Yanstart%7CRoadBook%7C1)  
Yando Noël | yanstart | [Lien US] | [Gestion des données utilisateur(inscription,connexion et administration du profile)](https://github.com/users/Yanstart/projects/1/views/1?pane=issue&itemId=105550752&issue=Yanstart%7CRoadBook%7C39) 
GAY Edward | maxeouw | Indicateurs de progression | [Lien US](https://github.com/users/Yanstart/projects/1/views/1?pane=issue&itemId=97556108&issue=Yanstart%7CRoadBook%7C4)
zanmo wilfried | zawil-10 | [Lien US] | 
BONGARTZ Maxime | Maxion38 | Page qui affiche tous les trajets parcourus | [Lien US](https://github.com/Yanstart/RoadBook/issues/20)  


D'accord, je vais rédiger l'ensemble des User Stories (US) individuelles pour le projet RoadBook, en respectant les critères définis et en couvrant toutes les fonctionnalités nécessaires. Chaque US inclura une description détaillée, la valeur pour le client, les critères d'acceptation, ainsi que les tâches techniques requises pour l'implémentation.

Je vais structurer la documentation de manière claire afin qu'elle puisse être utilisée directement par les étudiants et validée par un coach. Je te tiendrai informé dès que la page complète sera prête.

# Liste des User Stories du projet RoadBook

La liste suivante recense toutes les User Stories (US) individuelles identifiées pour le projet **RoadBook**. Chaque US est présentée avec son code unique et détaillée avec sa description, sa valeur pour le client, ses critères d’acceptation, les tâches techniques associées et une estimation de sa complexité/durée de développement. Ces US couvrent les fonctionnalités principales du RoadBook numérique, notamment l’enregistrement des séances de conduite, le suivi GPS des trajets, la validation des compétences par un moniteur, l’assistant intelligent à base d’IA, l’espace communautaire (forum), la marketplace automobile, ainsi que les aspects de sécurité et de gestion des données personnelles.

## US01 - En tant qu’apprenti conducteur, je souhaite enregistrer une séance de conduite dans mon RoadBook numérique afin de conserver un historique officiel de ma formation.

**Code :** US01  
**Description :** Cette user story concerne la numérisation du carnet de conduite obligatoire. L’apprenti dispose d’un **RoadBook numérique** où il peut saisir les détails de chaque session de conduite effectuée. L’interface propose un formulaire pour enregistrer une nouvelle séance avec des champs tels que la date, l’heure de début et de fin (ou durée), le type de route (ville, autoroute, etc.), le nom du moniteur ou guide présent, et d’éventuelles notes/commentaires. Une fois la séance enregistrée, elle apparaît dans l’historique du carnet de l’utilisateur, sous forme de liste chronologique. Chaque entrée du carnet inclut les informations requises (par ex. nombre d’heures cumulées, identités de l’apprenti et du moniteur, etc.) conformément au format officiel du RoadBook belge. Une fonctionnalité d’**export PDF** du carnet complet pourra être proposée pour générer un document respectant le format administratif (contenant toutes les données obligatoires et zones de signature numérique si nécessaire). Cette US inclut également la création du profil de l’apprenti lors de la première utilisation (informations personnelles de base) pour l’identification dans le carnet.  

**Valeur pour le client :** La numérisation du carnet de bord apporte une **solution moderne** à un processus jusque-là manuscrit. Pour l’apprenti, cela évite les pertes ou détériorations du carnet papier et lui fait gagner du temps dans la saisie des heures de conduite. Le moniteur et l’auto-école bénéficient d’un suivi plus fiable et centralisé. Cette fonctionnalité est cruciale car elle garantit le **suivi officiel de la formation**, élément obligatoire pour l’obtention du permis. En offrant un carnet numérique toujours accessible, l’application améliore l’expérience utilisateur et apporte une **valeur administrative** (conformité aux exigences légales) tout en posant les bases d’autres services (analyses de progression, export des données, etc.).  

**Critères d’acceptation :**  
- L’apprenti peut créer une nouvelle entrée de session de conduite en fournissant la date, la durée ou l’heure de début/fin, et le nom du moniteur/guide présent.  
- Une fois sauvegardée, la séance apparaît dans la liste du RoadBook avec un résumé (date, durée, moniteur, type de trajet…). Le total des heures de conduite se met à jour.  
- Si des champs obligatoires sont manquants ou invalides (ex : date future, durée non renseignée), une erreur est affichée et l’enregistrement est refusé.  
- Le format des données enregistrées correspond aux exigences officielles (par ex. heures cumulées arrondies correctement, nom du moniteur tel qu’inscrit officiellement).  
- (Optionnel) L’utilisateur peut exporter son carnet de conduite complet en PDF. Le PDF généré contient toutes les informations de chaque séance dans un format similaire au carnet papier officiel, incluant l’identité de l’apprenti, la liste de ses séances avec heures et moniteurs, et des emplacements pour signature numérique ou tampon officiel.  
- Les données de chaque séance sont persistantes : si l’utilisateur se déconnecte et revient plus tard, son historique de séances est intact et consultable.  

**Tâches techniques :**  
- **Conception UI/UX :** Créer l’interface de formulaire pour l’ajout d’une séance (écran ou dialogue "Nouvelle séance") et l’écran de consultation du RoadBook (liste des séances enregistrées). Prévoir une mise en page claire rappelant le carnet papier, avec éventuellement une indication du total d’heures accumulées.  
- **Développement Front-end :** Implémenter le formulaire de saisie avec validation des champs (date/heure, durée positive, texte pour nom du moniteur, etc.). Développer la page liste qui affiche les séances triées par date. Ajouter un bouton/export PDF sur la page du carnet.  
- **Développement Back-end :** Concevoir le modèle de données pour stocker une séance de conduite (entité Session avec date/heure, durée, utilisateur apprenti, nom du moniteur, notes…). Créer les API endpoints REST correspondants : *POST /sessions* (création d’une séance), *GET /sessions* (récupération des séances de l’utilisateur connecté), *GET /sessions/{id}/export* (génération du PDF du carnet, éventuellement regroupé au niveau utilisateur).  
- **Base de données :** Créer la table/collection **Sessions** reliée à l’utilisateur (clé étrangère vers l’ID de l’apprenti). Prévoir des champs pour chaque information (timestamps, texte, etc.). Indexer par utilisateur et date pour trier facilement l’historique.  
- **Export PDF :** Intégrer une bibliothèque de génération PDF (par ex. iText, PDFKit…) côté serveur. Développer la fonction qui formatte les données du carnet de l’utilisateur sous forme PDF en respectant la mise en page officielle (tableau des séances, champs d’identification, etc.).  
- **Vérifications et Tests :** S’assurer que seules les personnes autorisées peuvent enregistrer des séances (un apprenti ne peut ajouter des données que pour son propre compte). Tester la création, l’affichage et l’export sur divers scénarios (aucune séance, plusieurs séances, données manquantes).  
- **Dépendances techniques :** Nécessite le module d’authentification (pour lier les séances à l’utilisateur connecté). S’appuie sur un framework front-end (ex. React/Angular) pour la gestion du formulaire et de la liste, et sur l’API REST backend pour la persistance. La fonctionnalité PDF requiert une librairie tierce pour générer le document.  

**Estimation :** Complexité **moyenne**. Cette US implique du CRUD classique (création/lecture de données) et un export PDF optionnel. Environ **3 à 4 jours** de développement sont estimés (incluant front-end, back-end, tests), hors mise en place de l’authentification générale du système.

---

## US02 - En tant qu’apprenti conducteur, je souhaite que mes trajets soient géolocalisés et enregistrés automatiquement afin d’enrichir mon carnet sans effort.

**Code :** US02  
**Description :** Cette user story introduit la **géolocalisation automatique** des trajets de conduite. L’objectif est de permettre à l’application d’enregistrer en temps réel le parcours GPS d’une session de conduite, sans que l’apprenti ait à tout renseigner manuellement. Concrètement, l’utilisateur peut démarrer un suivi GPS au début d’une séance via l’application. Une carte s’affiche alors, montrant la position actuelle du véhicule, et l’application trace l’itinéraire au fur et à mesure. Sont collectés automatiquement des données telles que la **distance parcourue**, l’itinéraire emprunté (suite de points GPS), la durée du trajet et éventuellement les conditions de conduite (heure de la journée pour déduire s’il fait nuit, météo via une API tierce en option). À la fin de la session, l’apprenti arrête l’enregistrement ; la trajectoire est alors sauvegardée et associée à la séance dans le RoadBook. L’historique du carnet s’en trouve enrichi : l’utilisateur peut revoir sur une carte le trajet effectué pour chaque session. Pendant l’enregistrement, des informations en direct peuvent être affichées (distance actuelle, durée écoulée). Cette fonctionnalité nécessite l’accès aux capteurs GPS du dispositif et l’utilisation d’une API cartographique pour afficher la carte (par ex. Google Maps, OpenStreetMap).  

**Valeur pour le client :** Le suivi GPS automatique apporte une **valeur ajoutée importante** en enrichissant le carnet numérique de données objectives et détaillées. Pour l’apprenti, c’est un **gain de temps** et d’exactitude : il n’a pas besoin de saisir manuellement le parcours ou la distance, tout est capturé automatiquement. Cela lui permet également de revivre ses trajets et d’identifier quels types de routes ont été pratiqués. Pour le moniteur et l’auto-école, ces données offrent un aperçu plus complet de la formation de l’élève (ex : variété des itinéraires, distances totales parcourues). C’est un différenciateur clé pour l’application RoadBook par rapport au simple carnet papier, et cela contribue à **moderniser l’apprentissage** de la conduite en le rendant plus interactif et analytique.  

**Critères d’acceptation :**  
- Lorsqu’un apprenti démarre une session de conduite, il peut activer le mode “Enregistrement GPS”. L’application demande l’autorisation d’accéder à la localisation de l’appareil.  
- Une fois l’autorisation accordée, une carte s’affiche avec la position actuelle. Le système enregistre périodiquement la position GPS (par ex. chaque seconde ou tous les X mètres) et trace le **trajet en temps réel** sur la carte.  
- Pendant l’enregistrement, l’utilisateur peut voir la distance déjà parcourue et le temps écoulé.  
- L’utilisateur peut interrompre/terminer l’enregistrement à tout moment en appuyant sur “Arrêter”.  
- À l’arrêt, le trajet complet est sauvegardé et lié à l’entrée correspondante du RoadBook (soit création automatique d’une nouvelle entrée de séance avec le parcours, soit association à une entrée existante). Les données stockées comprennent au minimum la distance totale, la durée, et la série de coordonnées formant l’itinéraire.  
- L’utilisateur peut ensuite consulter le détail d’une séance enregistrée automatiquement : la carte du trajet est visible, ainsi que les statistiques (distance, durée).  
- Si l’utilisateur ne donne pas la permission de localisation, l’application affiche un message d’erreur ou une information indiquant que la géolocalisation est nécessaire pour cette fonctionnalité, et l’enregistrement ne démarre pas.  
- En cas de perte de signal GPS ou d’interruption (ex : application en arrière-plan trop longtemps), le système gère la situation en informant l’utilisateur et en sauvegardant le trajet partiel le cas échéant (critère de robustesse).  

**Tâches techniques :**  
- **Intégration GPS :** Utiliser l’API de géolocalisation du dispositif (HTML5 Geolocation API pour une web app, ou API native si appli mobile) pour obtenir la position courante en temps réel. Gérer les permissions utilisateur (demande d’accès à la localisation).  
- **Intégration cartographique :** Intégrer une solution de carte en direct, par exemple Google Maps SDK/API ou Leaflet avec OpenStreetMap. Ceci inclut l’affichage de la carte et le traçage dynamique du polyline du trajet. Nécessite une clé API pour Google Maps le cas échéant.  
- **Front-end :** Développer l’interface de suivi : un écran avec la carte et les informations en direct (bouton Démarrer/Arrêter, compteur de distance, timer). Implémenter la logique d’actualisation de la position sur la carte.  
- **Back-end :** Étendre le modèle de Session pour stocker les données de trajet (par exemple ajouter un champ `route` qui contiendra la liste des points GPS ou un identifiant vers un objet Itinéraire). Créer un endpoint *POST /sessions* (ou *PATCH /sessions/{id}*) qui accepte en payload les données GPS collectées ou permet de clôturer une session en y associant un trajet.  
- **Calculs supplémentaires :** Implémenter une fonction pour calculer la distance totale à partir des points GPS (si l’API carto ne le fournit pas directement). Cette fonction peut utiliser la formule de haversine ou un utilitaire de l’API de map.  
- **Stockage optimisé :** Si nécessaire, compresser l’itinéraire (par exemple via une polyline encodée) pour ne pas stocker des milliers de points. Ou alors limiter l’enregistrement à un point par intervalle raisonnable (ex: 1 point tous les 50m).  
- **Test terrain :** Effectuer des tests de la fonctionnalité en situation réelle (ou en simulant des coordonnées) pour vérifier la précision du tracé, la fiabilité de la connexion GPS, et l’expérience utilisateur (fluidité de la carte pendant le trajet).  
- **Dépendances techniques :** Nécessite un accès Internet et aux services de localisation. L’API cartographique choisie doit être compatible avec le framework front. Veiller aux quotas de l’API (surtout pour Google Maps). Assurer la compatibilité mobile (écrans tactiles) vu que la fonction sera souvent utilisée sur smartphone.  

**Estimation :** Complexité **élevée**, car cette US mobilise des compétences en temps réel, l’intégration d’API externes (GPS, cartographie) et le traitement de données géographiques. Environ **5 à 7 jours** de développement sont prévus, incluant l’interface carto, la gestion GPS, le stockage et les tests sur différents appareils.

---

## US03 - En tant que moniteur, je souhaite valider les compétences d’un apprenti via l’application afin de certifier sa progression.

**Code :** US03  
**Description :** Cette user story vise à intégrer au RoadBook un système d’**évaluation interactive des compétences** de conduite. Chaque apprenti conducteur doit acquérir un ensemble de compétences (manœuvres, connaissances du code de la route, conduite sur différents types de routes, etc.) au cours de sa formation. L’application présentera la liste structurée de ces compétences à atteindre. Le rôle du moniteur (ou guide) est de **valider** chacune de ces compétences lorsque l’apprenti a démontré sa maîtrise. Concrètement, via l’interface, le moniteur pourra accéder au profil de l’apprenti qu’il supervise et y voir la liste des compétences (par exemple : "Stationnement en créneau", "Conduite sur autoroute", "Maîtrise du véhicule en cas d’urgence", etc.). Pour chaque compétence, le moniteur a la possibilité de la marquer comme "acquise" ou "validée", éventuellement en ajoutant un commentaire ou une signature électronique pour preuve. Dès qu’une compétence est validée, cela s’enregistre dans le système et est visible par l’apprenti (par exemple avec un indicateur vert ou une coche). L’apprenti peut également s’auto-évaluer en amont en marquant les compétences qu’il pense avoir travaillées, mais seule la validation du moniteur fait foi pour le carnet officiel. Le système de validation contribue ainsi à un tableau de bord de progression global (par ex. X compétences sur Y validées).  

**Valeur pour le client :** Cette fonctionnalité formalise le **suivi pédagogique** au sein de l’application. Pour l’apprenti, voir ses compétences validées progressivement est **motivant** et lui permet de savoir où il en est (et ce qu’il reste à travailler). Pour le moniteur et l’auto-école, c’est un moyen de **certifier officiellement** la progression de l’élève dans le carnet numérique, remplaçant les signatures manuelles du carnet papier. Cela améliore la fiabilité du processus (moins de risque de tricherie ou d’oubli de signature) et facilite le **dialogue pédagogique** : l’élève voit instantanément le retour sur sa performance, et le moniteur peut cibler ses retours sur les compétences non acquises. C’est un élément clé pour faire du RoadBook une solution complète de suivi de formation, allant au-delà du simple relevé d’heures de conduite.  

**Critères d’acceptation :**  
- Une liste prédéfinie de compétences requises est disponible dans l’application (conforme au programme de formation officiel). Cette liste est visible dans le profil de chaque apprenti.  
- Le moniteur (connecté avec un compte de type "Moniteur") peut accéder à la fiche de l’apprenti qu’il encadre. Il voit pour cet apprenti la liste de ses compétences avec leur statut (non commencée, en cours/à pratiquer, en attente validation, validée).  
- Pour chaque compétence, le moniteur peut effectuer une action de validation : par exemple en cochant une case "Validée" ou en cliquant un bouton "Valider cette compétence".  
- Lorsqu’il valide, il peut ajouter un court commentaire (optionnel) pour donner du feedback (ex: "Bonne maîtrise de la manœuvre, à continuer de pratiquer pour gagner en rapidité").  
- Après validation, la compétence apparaît comme **validée** pour l’apprenti (par ex. avec une coche verte et la date/nom du validateur). L’apprenti reçoit éventuellement une notification de cette validation.  
- Seuls les moniteurs autorisés peuvent valider une compétence d’un apprenti : un apprenti ne peut pas s’auto-valider (il peut au mieux indiquer "à valider" en auto-évaluation). Si un apprenti essaie de valider lui-même sans droit, l’action est refusée.  
- Le système empêche également un moniteur de valider des compétences pour un apprenti qui n’est pas lié à lui (par ex. un moniteur ne voit pas les profils des apprentis qu’il ne suit pas). **(Hypothèse :** lien moniteur-apprenti établi en amont, par ex. via un code ou lors de l’inscription de la session de conduite).  
- Le tableau de bord de l’apprenti affiche le nombre de compétences validées sur le total. Par exemple, une barre de progression ou un pourcentage se met à jour après chaque validation.  
- Exemple de scénario : *Étant donné* qu’un apprenti a effectué un créneau en conditions réelles pendant une session, *quand* le moniteur ouvre la liste des compétences de cet apprenti et valide la compétence "Stationnement en créneau", *alors* l’application marque cette compétence comme validée avec la date du jour et le nom du moniteur, et l’apprenti voit immédiatement cette mise à jour sur son profil.  

**Tâches techniques :**  
- **Modèle de données :** Créer une structure de données pour les compétences. Par exemple, une table **Skills** listant toutes les compétences possibles (avec identifiants, description) et une table de liaison **UserSkills** (ou champ dans le profil) pour le statut de chaque compétence par apprenti. Inclure champ “validated_by” (référence moniteur) et “date_validated” pour historiser.  
- **Backend/API :** Implémenter des endpoints pour récupérer la liste des compétences d’un apprenti (*GET /users/{id}/skills*), et pour valider une compétence (*POST /users/{id}/skills/{skillId}/validate* avec éventuellement commentaire). Ces endpoints devront vérifier l’autorisation (seul un moniteur lié peut valider).  
- **Gestion des rôles et permissions :** Mettre en place un attribut de rôle pour les comptes (ex: rôle “Apprenti” vs “Moniteur”). Adapter la logique d’authentification/autorisation dans l’API pour restreindre l’accès aux fonctionnalités de validation aux comptes moniteur.  
- **Front-end Apprenti :** Développer la vue de l’apprenti listant ses compétences et montrant clairement celles qui sont acquises ou en attente. Cette vue peut permettre à l’apprenti de marquer des compétences comme “pratiquée” (auto-évaluation) sans les valider, pour informer le moniteur.  
- **Front-end Moniteur :** Développer une interface pour le moniteur. Par exemple, un moniteur voit la liste de ses apprentis (peut-être assignés à son compte) et en sélectionnant un apprenti, il accède à la liste des compétences de celui-ci. Chaque compétence non encore validée a un bouton/checkbox de validation. Inclure un champ de texte pour ajouter un commentaire lors de la validation.  
- **Notification :** (Optionnel) Envoyer une notification ou un email à l’apprenti lorsque le moniteur valide une compétence, pour l’informer en temps réel.  
- **Tests :** Vérifier le bon fonctionnement du cycle : un moniteur peut valider et cela se reflète bien côté apprenti. Tester les restrictions : un apprenti ne peut pas se valider lui-même, un moniteur non lié ne peut pas accéder, etc.  
- **Dépendances :** Cette US dépend de l’existence d’un système de compte moniteur et apprenti et de leur liaison. Il faudra peut-être une fonctionnalité séparée pour **lier un moniteur à un apprenti** (par exemple via un code d’invitation ou l’enregistrement d’une session commune). Si cette liaison n’est pas encore gérée ailleurs, la simuler ou la créer (par ex. dans US01, associer un moniteur en saisissant son email permettrait de créer le lien).  

**Estimation :** Complexité **moyenne**, car il faut gérer des règles de validation et des permissions d’accès. En terme de charge, on peut estimer **4 jours de développement** (2 jours backend pour modèles & API, 2 jours front-end pour interfaces apprenti et moniteur), sans compter la gestion fine des rôles si celle-ci est nouvelle (ajouter 1 jour éventuellement pour intégrer un système de rôles si pas encore fait).

---

## US04 - En tant qu’apprenti conducteur, je souhaite bénéficier d’un assistant intelligent qui me donne des rappels et des conseils personnalisés afin de rester motivé et progresser efficacement.

**Code :** US04  
**Description :** Cette user story introduit un **assistant virtuel intelligent** au sein de l’application, destiné à accompagner l’apprenti tout au long de son parcours. L’assistant s’appuie sur les données du profil de l’utilisateur et de son RoadBook pour fournir des **notifications proactives** et des **recommandations personnalisées**. Par exemple, l’assistant analyse la fréquence des sessions de conduite : s’il détecte qu’aucune nouvelle séance n’a été enregistrée depuis un certain temps (ex: 7 jours), il envoie un rappel incitant l’apprenti à planifier une session (`"Vous n’avez pas conduit depuis une semaine, pensez à vous exercer pour ne pas perdre la main."`). De même, l’assistant peut utiliser des informations comme la date d’expiration du permis provisoire (si renseignée dans le profil) pour rappeler les échéances administratives (`"Votre permis provisoire expire dans 2 mois : avez-vous planifié votre examen ?"`). Après chaque session de conduite enregistrée, l’assistant peut également fournir un **conseil personnalisé** en fonction du contexte de la séance. Par exemple, si l’apprenti vient d’enregistrer un trajet essentiellement urbain, l’assistant pourrait suggérer : `"Astuce : Essayez de conduire de nuit ou sur autoroute lors d’une prochaine séance pour diversifier votre expérience."` (même si, pour le POC, ces conseils pourront être basés sur des règles simples ou aléatoires plutôt que sur une vraie IA). En plus des rappels et conseils, l’assistant se manifeste sous la forme d’un **tableau de bord** qui met en avant la progression de l’apprenti : nombre d’heures conduites, % de compétences validées, types de routes couvertes, etc., afin de donner une vision globale de ses accomplissements et des axes à améliorer.  

**Valeur pour le client :** L’assistant intelligent apporte une dimension **personnalisée et proactive** à l’application. Pour l’apprenti, c’est un coach numérique qui le garde engagé et motivé. Les rappels intelligents l’aident à garder le rythme de ses entraînements et à ne pas négliger sa formation (ce qui peut arriver en l’absence de suivi). Les conseils individualisés permettent de **combler ses lacunes** en lui suggérant des axes d’amélioration qu’il n’aurait pas identifiés seul. Cela améliore son apprentissage et, in fine, ses chances de réussite à l’examen. Pour le client (porteur du projet), cette fonctionnalité différencie fortement RoadBook des simples carnets numériques concurrents en offrant un vrai **accompagnement pédagogique continu**, appuyé par les données. C’est un argument de valeur ajoutée pour attirer et retenir les utilisateurs sur la plateforme.  

**Critères d’acceptation :**  
- **Rappels de fréquence de conduite :** Si un apprenti n’a enregistré aucune nouvelle session depuis X jours (par ex. 7 jours), alors l’assistant génère un rappel. Ce rappel peut se manifester par une notification dans l’application (ou push notification) ou un message sur le tableau de bord du profil. Le message de rappel est explicite quant au motif (inactivité) et encourage à agir (planifier une session).  
- **Rappel d’échéance administrative :** Si l’apprenti a renseigné une date d’expiration de son permis provisoire (ou autre date critique), l’assistant surveille cette date et, à des intervalles prédéfinis (par ex. 3 mois avant, 1 mois avant), affiche un rappel du type *"Échéance à venir : ..."* avec éventuellement des conseils (ex: démarches à faire).  
- **Conseil post-séance :** Après la fin d’une séance de conduite enregistrée (manuellement ou via GPS), l’assistant fournit immédiatement un retour ou une astuce. Critère : un message de conseil apparaît sur l’écran de fin de session ou dans la notification de fin, contenant soit une félicitation soit une recommandation. Le contenu du conseil dépend de données simples de la session (ex: type de trajet, compétences travaillées). *Exemple:* après un trajet sans conduite de nuit dans l’historique récent, conseiller d’essayer la conduite de nuit.  
- **Tableau de bord personnalisé :** L’apprenti a accès à un écran de synthèse affichant ses statistiques : total d’heures conduites, nombre de sessions, % de compétences validées, répartition des types de routes (ville/campagne/autoroute) s’il y a des données. Critère : les données affichées se mettent à jour au fur et à mesure que l’utilisateur enregistre des sessions ou valide des compétences.  
- **Personnalisation de l’assistant :** (Pour le POC, on peut simplifier) Les règles déclenchant les rappels et conseils sont codifiées (pas de machine learning complexe). Cependant, les messages doivent être pertinents au contexte de l’utilisateur. Critère d’acceptation : les exemples cités (rappel après 7 jours d’inactivité, rappel d’échéance, conseil post-séance) sont effectivement implémentés et testés.  
- **Gestion des notifications :** L’utilisateur doit pouvoir voir les rappels/conseils non lus sur l’application (par exemple via une icône de notification ou une section "Assistant"). Un critère de réussite : lorsqu’un rappel est généré, il apparaît clairement (impossible de le manquer), et une fois consulté il n’est plus signalé comme nouveau.  
- L’utilisateur ne se sent pas submergé : les rappels ne doivent pas être excessivement fréquents ni inappropriés. (Ce point sera validé en test utilisateur plutôt que via un critère binaire).  

**Tâches techniques :**  
- **Mécanisme de planification (scheduler) :** Mettre en place un job planifié côté serveur ou une vérification à chaque connexion de l’utilisateur pour détecter les conditions de rappel. Par exemple, une tâche quotidienne qui marque les comptes inactifs depuis 7j et envoie une notification correspondante.  
- **Stockage des méta-données :** Assurer que la date de dernière session, la date d’expiration de permis, etc., sont bien stockées et facilement requêtables. Ajouter un champ dans le profil utilisateur pour la date de permis provisoire si applicable.  
- **Notifications :** Implémenter un système de notifications in-app. Cela peut être une table **Notifications** en base, avec type (rappel/conseil), message, destinataire, statut (lu/non lu). Développer l’API *GET /notifications* pour qu’un client puisse récupérer les notifications de l’utilisateur connecté. Si possible, intégrer des push notifications (via service worker pour une PWA, ou Firebase Cloud Messaging si appli mobile) – mais pour le POC, une simple indication dans l’UI peut suffire.  
- **Génération de contenu de rappel/conseil :** Codifier les règles :  
  - Rappel d’inactivité : requête sur les sessions de l’utilisateur, si `derniereSession < aujourd’hui - 7j` => créer notification.  
  - Rappel d’échéance : comparer la date d’expiration du permis à la date actuelle, si dans 3 mois => notification, si dans 1 mois => relance.  
  - Conseil post-séance : après qu’une session est sauvegardée (trigger après *POST /sessions*), appeler une fonction qui génère un conseil. Cette fonction peut utiliser un ensemble de règles simples (par ex, si aucune session de nuit -> conseil "essayez de conduire de nuit", si beaucoup de freinages brusques enregistrés -> conseil "essayez d’anticiper plus pour freiner en douceur", etc.). Si le POC ne permet pas de vraie analyse, on peut définir un pool de conseils génériques et en afficher un au hasard, ou basé sur l’heure de conduite.  
- **Tableau de bord :** Développer l’écran de dashboard de progression. Côté backend, créer un endpoint *GET /me/stats* qui retourne les indicateurs calculés (total heures = somme des durées de sessions, % compétences = nombre compétences validées / total, etc.). Côté front, afficher ces statistiques de manière visuelle (barres, jauges, nombres clés).  
- **Interface utilisateur :** Intégrer l’assistant dans l’UI global : par exemple, une section "Assistant" ou des encarts sur la page d’accueil du profil. Créer un composant pour afficher les messages de l’assistant (rappels/conseils) avec possibilité de les rejeter/fermer.  
- **Tests :** Simuler différents profils d’utilisateurs (actif, inactif, proche échéance, etc.) pour vérifier que les bonnes notifications apparaissent. Tester que l’apparition des conseils post-session n’impacte pas la sauvegarde de session. S’assurer qu’aucune notification n’est envoyée de manière erronée (ex: pas de rappel d’inactivité le lendemain d’une session).  
- **Dépendances :** Peut nécessiter un service de notification tiers si on implémente de vraies push (pas obligatoire pour POC). Pas de heavy AI nécessaire, mais possibilité d’utiliser une librairie de scheduling (ex: node-cron pour Node.js). L’UI du tableau de bord peut utiliser des librairies graphiques simples pour jauges si désiré.  

**Estimation :** Complexité **moyenne** (la logique est majoritairement basée sur des règles prédéfinies, sans algorithmes IA complexes pour le POC). Le développement est découpé en plusieurs sous-fonctionnalités (notifications, dashboard, logique de conseils) qu’on peut estimer à **5 jours** au total. Par exemple : 2 jours pour le système de notifications/rappels, 1 jour pour le module de conseils post-séance, 2 jours pour le tableau de bord et l’intégration front-end de l’assistant.

---

## US05 - En tant qu’utilisateur, je souhaite accéder à un forum communautaire pour échanger avec d’autres conducteurs afin d’obtenir de l’aide et partager des expériences.

**Code :** US05  
**Description :** Cette user story couvre la mise en place d’un **espace communautaire** au sein de RoadBook, sous la forme d’un forum de discussion. Tous les utilisateurs (apprentis, moniteurs, conducteurs expérimentés…) peuvent y participer. Le forum permet de **poster des messages** publics sous forme de sujets de discussion, de **répondre** aux questions ou témoignages des autres et de créer une véritable communauté d’entraide. Par exemple, un apprenti peut poster un sujet : *"Comment gérer le stress avant l’examen pratique ?"* ; d’autres membres (apprentis ayant réussi, moniteurs, etc.) peuvent répondre avec leurs conseils et expériences. De même, un utilisateur peut partager une anecdote ou une réussite (ex: *"J’ai réussi mon créneau du premier coup aujourd’hui !"*) et recevoir des félicitations ou des commentaires. Le forum est structuré en fils de discussion, avec une liste de sujets (titre + auteur + date + éventuellement nombre de réponses) et, pour chaque sujet, une page contenant le message initial et les réponses dans l’ordre chronologique. Une fonctionnalité de base de **modération** peut être envisagée (suppression de messages inappropriés par un admin), mais pour le POC on se concentre sur le cœur : création, lecture et réponse aux sujets. L’UI peut s’inspirer de forums classiques : un **liste des topics** récents et un formulaire pour créer un nouveau topic.  

**Valeur pour le client :** L’espace communautaire apporte un **aspect social et collaboratif** essentiel au projet. Pour les utilisateurs apprentis, c’est une mine d’or de conseils et de soutien moral – ils peuvent poser des questions et recevoir des réponses de personnes qui sont passées par là, ce qui peut les aider à surmonter des difficultés (techniques ou psychologiques). Cela crée un **sentiment d’appartenance** à une communauté, brisant l’isolement que l’on peut ressentir pendant l’apprentissage de la conduite. Pour les moniteurs, c’est un lieu où ils peuvent apporter de l’aide au-delà des heures de cours, renforçant leur rôle de mentor. Pour le projet RoadBook lui-même, un forum actif augmente l’**engagement** des utilisateurs (ils reviennent régulièrement consulter les discussions) et génère du contenu précieux. C’est également un bon moyen d’attirer de nouveaux utilisateurs via le bouche-à-oreille ou le référencement si certaines discussions sont publiques. En somme, le forum **fédère** la communauté RoadBook et prolonge l’intérêt de l’application au-delà de la simple logistique des heures de conduite.  

**Critères d’acceptation :**  
- **Consultation des sujets :** L’utilisateur peut accéder à la page "Communauté/Forum" et y voir la liste des sujets de discussion. Par défaut, les sujets sont classés du plus récent au plus ancien. Pour chaque sujet dans la liste, on voit le titre du sujet, le nom ou pseudonyme de l’auteur, la date/heure de création, et éventuellement le nombre de réponses.  
- **Création d’un sujet :** Un utilisateur connecté peut créer un nouveau sujet en renseignant un titre et le contenu de son message. Critère : après validation, le nouveau sujet apparaît en tête de liste des discussions, avec lui comme auteur et l’heure actuelle. Le contenu complet est visible lorsqu’on ouvre le sujet.  
- **Affichage d’un sujet :** En sélectionnant un sujet, l’utilisateur voit la discussion complète : le message initial suivi des réponses, triées du plus ancien au plus récent. Pour chaque message (post initial ou réponse), on affiche l’auteur, la date et le texte.  
- **Répondre à un sujet :** Un utilisateur connecté peut poster une réponse dans un sujet existant via un champ de texte/bouton "Répondre". Critère : une fois postée, la réponse apparaît à la suite des autres dans la discussion, avec l’auteur et la date correcte. La liste des sujets peut indiquer que ce sujet a une nouvelle réponse (par ex. en le remontant en tête ou en incrémentant un compteur de réponses).  
- **Contraintes d’accès :** Seuls les utilisateurs inscrits et connectés peuvent créer des sujets ou répondre (critère : si un non connecté tente de poster, l’application le redirige vers la page de connexion ou affiche un message "Veuillez vous connecter pour participer"). En revanche, la lecture du forum peut être ouverte à tous (ou également réservée aux membres connectés, à définir ; pour le POC on peut autoriser la lecture publique).  
- **Modération de base :** (Optionnel pour POC) Un administrateur ou modérateur peut supprimer un sujet ou un message s’il est inapproprié. Critère : cette action de modération retire le contenu de la vue générale. (Si implémentée, on testera qu’un utilisateur normal n’a pas accès à cette action).  
- **Exemple de scénario :** *Étant donné* un utilisateur apprenti connecté qui a une question, *quand* il crée un sujet dans le forum avec un titre "Conseils pour conduire sur autoroute ?" et un message décrivant sa situation, *alors* le sujet apparaît sur le forum et *lorsque* d’autres utilisateurs répondent (ex: un moniteur donne des astuces), *alors* l’apprenti peut voir les réponses sous son message.  

**Tâches techniques :**  
- **Modèle de données :** Créer une table/collection **Posts** pour les sujets de forum avec champs : id, titre, contenu, auteur (référence utilisateur), date de création. Créer une table/collection **Replies** ou utiliser une auto-référence dans Posts pour représenter les réponses : chaque réponse a un id, un contenu, un auteur, une date, et référence le sujet parent (post initial). Alternativement, on peut modéliser chaque message comme un "post" avec un champ parent_id (null pour sujet principal, ou id du sujet pour une réponse).  
- **API Backend :** Développer les endpoints REST nécessaires :  
  - *GET /forum/posts* : liste tous les sujets (avec possiblement pagination).  
  - *POST /forum/posts* : créer un nouveau sujet (attend titre + contenu, utilisateur auth).  
  - *GET /forum/posts/{id}* : obtenir le détail d’un sujet (contenu du post initial + peut-être les réponses intégrées, ou sinon un autre endpoint).  
  - *POST /forum/posts/{id}/replies* : ajouter une réponse au sujet {id}.  
  - (Optionnel admin) *DELETE /forum/posts/{id}* ou /replies/{id} pour la modération.  
- **Front-end :**  
  - Écran liste des sujets : développer une page affichant la liste récupérée via *GET /forum/posts*. Chaque item est cliquable pour voir le sujet. Ajouter un bouton ou lien "Nouveau sujet" qui ouvre un formulaire.  
  - Formulaire nouveau sujet : champ texte pour le titre, textarea pour le contenu, bouton Envoyer. Appel *POST /forum/posts* puis redirection vers le nouveau sujet.  
  - Page de sujet : affiche le post initial (titre + contenu + auteur + date) en haut, puis liste des réponses en dessous. En bas de page, champ pour répondre + bouton, qui fait appel à *POST /forum/posts/{id}/replies* puis rafraîchit la liste des réponses.  
  - Gérer les états de connexion : si non connecté, désactiver ou masquer les formulaires de création/réponse et afficher un message ou un lien de connexion.  
  - (Optionnel) Indicateur de nouveau messages : on peut par simplicité faire remonter un sujet en haut de la liste lorsqu’il a une nouvelle réponse (donc *GET /forum/posts* pourrait trier par date de dernier message plutôt que création initiale).  
- **Authentification :** S’assurer que l’utilisateur est authentifié pour les appels de création/réponse. Utiliser le token de session ou JWT dans les requêtes correspondantes.  
- **Tests :** Vérifier qu’on peut créer un sujet et qu’il apparaît correctement. Tester le fait de répondre et voir la réponse apparaître. Tester les restrictions (un non-auth ne peut poster). Vérifier que les données en base correspondent (suppression d’un utilisateur n’entraîne pas incohérence, etc.).  
- **Dépendances :** Cette US s’appuie sur le système utilisateur (profils, authentification). Pas de dépendance externe majeure, le forum peut être implémenté avec des outils standards (une DB pour stocker les messages). Si on veut un éditeur riche (avec mise en forme, images), cela ajoute des bibliothèques JS (pas nécessaire pour POC, le contenu brut textuel suffit).  

**Estimation :** Complexité **moyenne**. Mettre en place un forum simple est assez classique (création et affichage de contenus), mais cela implique plusieurs écrans et interactions. On estime environ **4 jours de développement** : 2 jours pour la partie backend (models et endpoints), 2 jours pour la partie front-end (interfaces, intégration API, tests UX). La modération et quelques fioritures éventuelles pourraient ajouter 1 jour, mais peuvent être laissées pour plus tard.

---

##  US06 : Description

En tant qu'utilisateur, je veux pouvoir **acheter et vendre des articles** via une plateforme sécurisée dans l'application, avec gestion des annonces, des images et des transactions.

---

##  User Stories

###  US1 - Affichage des annonces

**En tant que** utilisateur  
**Je veux** voir une liste d'articles disponibles  
**Afin de** découvrir ce qui est en vente

#### Critères d'acceptation :
- Grille responsive (2 colonnes)
- Affichage de l'image, titre, prix et vendeur
- Pull-to-refresh
- Message si liste vide
- Adapté au thème light/dark

---

### US2 - Publication d'annonce

**En tant que** vendeur  
**Je veux** publier une annonce avec photo  
**Afin de** vendre mes articles

#### Critères d'acceptation :
- Formulaire avec : titre, description, prix
- Upload d'image depuis la galerie
- Prévisualisation de l'image sélectionnée
- Validation des champs obligatoires
- Feedback visuel après publication

---

### US3 - Gestion des permissions

**En tant que** utilisateur  
**Je veux** être informé si l'accès à la galerie est refusé  
**Afin de** corriger le problème

#### Critères d'acceptation :
- Demande de permission au premier usage
- Toast d'erreur si refusé
- Lien vers paramètres si permission refusée

---

###  US4 - Historique des transactions

**En tant que** utilisateur  
**Je veux** voir mes achats/ventes passés  
**Afin de** suivre mon activité

####  Critères d'acceptation :
- Onglet "Historique" séparé
- Statut des transactions (complété/annulé)
- Filtrage par date/type

---

## US07 - En tant qu’utilisateur, je souhaite que mes données personnelles soient sécurisées et gérées conformément aux lois afin d’utiliser l’application en toute confiance.

**Code :** US07  
**Description :** Cette user story traite des aspects de **sécurité** et de **protection des données personnelles** dans l’application RoadBook. Bien qu’elle ne corresponde pas à une fonctionnalité visible comme les autres, elle exprime une exigence fondamentale du point de vue utilisateur : la confiance dans la plateforme. Concrètement, cela signifie que l’application doit respecter le **RGPD (Règlement Général sur la Protection des Données)** et les bonnes pratiques de sécurité informatique. À l’inscription, l’utilisateur doit être informé de l’utilisation de ses données et donner son consentement explicite (par exemple en acceptant les CGU et la politique de confidentialité). Les données personnelles collectées – telles que l’identité (nom, prénom), l’âge, le courriel, ainsi que les données sensibles comme la **localisation GPS** des trajets ou les performances (compétences validées) – doivent être stockées de manière sécurisée (base de données protégée, mots de passe hashés, communications chiffrées en TLS/HTTPS). De plus, l’utilisateur doit garder le contrôle sur ses données : pouvoir accéder à ses informations de profil, les modifier, voire les supprimer (droit à l’oubli) le cas échéant. Aucune donnée ne doit être partagée à des tiers sans consentement. Par ailleurs, la conception même du RoadBook numérique doit intégrer la **confidentialité dès la conception** (privacy by design) : par exemple, les données de localisation ou d’usage utilisées pour l’assistant IA pourraient être anonymisées pour des analyses statistiques. Enfin, des mesures de sécurité doivent protéger l’accès aux données : authentification requise pour accéder au profil, rôles empêchant un utilisateur lambda d’accéder aux infos d’un autre, sauvegardes chiffrées, etc. Cette US est transversale, impactant tout le système, pour garantir une application fiable et conforme.  

**Valeur pour le client :** La confiance des utilisateurs est primordiale. En assurant la sécurité et la conformité légale des données, RoadBook évite non seulement des problèmes juridiques (amendes RGPD, etc.), mais surtout crée un **climat de confiance** qui encourage les utilisateurs à adopter la plateforme. Un apprenti conducteur sera bien plus enclin à utiliser régulièrement l’application s’il sait que ses informations personnelles (comme ses trajets ou ses données d’identité) ne seront pas divulguées ni utilisées abusivement. C’est un **facteur de réassurance** qui peut faire la différence face à d’autres solutions moins transparentes. Pour le client (l’entreprise), c’est également la garantie de bâtir une réputation solide et d’éviter des catastrophes (fuites de données, piratages) qui nuiraient au projet. En résumé, cette user story apporte une **valeur invisible mais fondamentale** : elle sous-tend toutes les autres fonctionnalités en assurant qu’elles fonctionnent de manière sûre et éthique, ce qui en fin de compte protège le client et les utilisateurs.  

**Critères d’acceptation :**  
- **Consentement utilisateur :** Lors de l’inscription ou de la première utilisation, l’utilisateur doit accepter explicitement la politique de confidentialité. Critère : une case à cocher "J’accepte que mes données soient utilisées conformément à la politique de confidentialité" est présente et obligatoire pour créer un compte. L’accès aux documents (CGU/Privacy policy) est fourni.  
- **Connexion sécurisée :** Toutes les communications entre l’application (front-end) et le serveur backend doivent se faire via une connexion chiffrée (HTTPS). Critère : si on accède en HTTP, rediriger vers HTTPS.  
- **Protection des comptes :** Les mots de passe des utilisateurs sont stockés de manière sécurisée (hash + sel). Critère vérifiable en test : en base de données, aucun mot de passe en clair. À la connexion, une procédure de vérification robuste est utilisée (par ex. JWT ou sessions sécurisées).  
- **Contrôle d’accès aux données :** Un utilisateur authentifié ne peut accéder qu’aux données le concernant (à part dans le forum où les messages sont publics, etc.). Critère : en appelant une API avec un token utilisateur X pour des données de l’utilisateur Y, le serveur renvoie une erreur d’autorisation. De même, un apprenti ne peut voir que son propre carnet, un moniteur ne peut voir que les données de ses élèves autorisés, etc.  
- **Droit de rectification et suppression :** L’utilisateur peut mettre à jour ses informations de profil (email, mot de passe, etc.) via une interface dédiée de gestion du compte. Critère : une page "Mon profil" permet de modifier au moins certaines données et de sauvegarder; les changements sont reflétés en base. De plus, l’utilisateur peut demander la suppression de son compte (pour le POC, éventuellement via une demande manuelle, ou un bouton "Supprimer mon compte" qui efface ses données). Critère : après suppression, les données personnelles de l’utilisateur n’apparaissent plus dans le système (on peut anonymiser ses posts de forum par ex.).  
- **Sécurité des données sensibles :** Les données particulièrement sensibles (comme la localisation GPS des trajets, ou les commentaires de l’instructeur) sont traitées avec confidentialité. Par exemple, ces données ne sont pas visibles par d’autres utilisateurs non autorisés. Critère : vérifier qu’aucune API publique ne renvoie de localisation précise sans contrôle d’accès.  
- **Sauvegardes et logs sécurisés :** (En pratique difficile à vérifier dans un POC, mais on peut l’énoncer) Les sauvegardes de la base de données, si effectuées, sont chiffrées ou stockées dans un endroit sécurisé. Les logs n’incluent pas de données personnelles en clair (ou alors ils sont protégés).  
- **Parental consent (utilisateurs mineurs) :** Si l’utilisateur indique être mineur (moins de 18 ans), l’application doit demander une confirmation de consentement parental. Critère : par exemple, un champ date de naissance est requis à l’inscription, et si l’âge < 18, afficher un message "Assurez-vous d’avoir l’accord de vos parents pour utiliser cette application" dans la politique, ou demander une adresse email parent pour validation (pour le POC, mention informative au minimum).  
- **Conformité RGPD globale :** L’application tient un registre des traitements (en doc interne) et respecte les droits d’accès de l’utilisateur à ses données. (Critère plus qualitatif : pendant la phase de test et validation, un audit rapide des données collectées vs. consentements sera fait pour s’assurer qu’on est aligné avec la réglementation).  

**Tâches techniques :**  
- **Authentification sécurisée :** Utiliser un module/bibliothèque éprouvé pour la gestion des comptes (par exemple, si Node.js: Passport.js ou Auth0, etc., ou un propre module avec bcrypt pour les mots de passe). Mettre en place les routes d’inscription/connexion avec validations (email unique, mot de passe fort).  
- **Mise en place HTTPS :** Configurer le serveur (ou l’hébergement PaaS) pour servir en HTTPS. Si en développement local, utiliser un certificat auto-signé pour tester.  
- **Écriture de la politique de confidentialité et CGU :** Collaborer avec le client pour rédiger un texte clair expliquant quelles données sont collectées et pourquoi. Intégrer ce texte dans l’application (page statique accessible depuis un lien).  
- **Interface de gestion du profil :** Développer la page permettant à l’utilisateur de voir et éditer ses infos de profil (au moins email, mot de passe, éventuellement nom/pseudo). Inclure une option de suppression de compte. Sur activation de la suppression, effectuer les opérations nécessaires en backend (suppression/anonymisation).  
- **Vérifications backend :** Auditer toutes les routes API existantes pour s’assurer qu’elles vérifient bien l’identité/autorisation. Par ex., *GET /sessions* renvoie uniquement les sessions de l’utilisateur authentifié (filtrage par userId obligatoire côté serveur), *POST /sessions* enregistre avec l’userId du token, etc. Ajouter des middleware d’auth où nécessaire.  
- **Chiffrement & stockage sécurisé :** S’assurer que la base de données est configurée avec des accès protégés (mot de passe fort, pas exposée publiquement). Envisager de chiffrer certains champs sensibles en base si besoin (par ex. les notes de l’instructeur pourraient être privées). Probablement pas nécessaire pour toutes données du POC, mais au moins les mots de passe avec bcrypt.  
- **Gestion des droits (RBAC) :** Étant donné qu’il y a des rôles (apprenti, moniteur, admin), implémenter un système de Role-Based Access Control basique. Par exemple, taguer les endpoints admin et moniteur, et vérifier le rôle du token. Empêcher un apprenti d’appeler des routes réservées moniteur.  
- **Logs et monitoring :** Configurer le logging de manière à exclure les données personnelles ou à les masquer. Par exemple, ne pas logguer les tokens ou adresses email en clair dans la console. Si possible, mettre en place un monitoring d’erreurs (ex: Sentry) pour réagir en cas d’exception, sans y inclure de données privées.  
- **Tests de sécurité :** Réaliser des tests de pénétration basiques ou utiliser des outils automatisés (lint sécurité, audit dépendances) pour vérifier qu’il n’y a pas de failles évidentes (injection SQL, XSS, etc.). Par exemple, tester des appels non autorisés à des endpoints, s’assurer qu’ils sont bien bloqués; tenter des inputs malveillants dans les formulaires (scripts…) pour voir si échappement correct.  
- **Mise en conformité RGPD :** Documenter en interne la liste des données personnelles stockées, leur usage, la durée de conservation (pour le POC, toutes les données peuvent être conservées durant le projet, mais on note qu’un mécanisme d’effacement est prêt). Prévoir éventuellement un mécanisme d’export des données de l’utilisateur (droit d’accès) sur demande, même si non automatisé dans le POC.  

**Estimation :** Complexité **moyenne à élevée** (surtout élevée en importance). Beaucoup de ces éléments s’appuient sur des standards ou bibliothèques, donc le temps de dev pur n’est pas énorme, mais la rigueur demandée est haute. On peut estimer **3 à 5 jours** de travail pour mettre en place et vérifier l’ensemble de ces aspects de sécurité et conformité. Par exemple : 1 jour pour intégrer un auth sécurisé (hash mdp, JWT), 1 jour pour l’écran profil/paramètres, 1 jour pour la politique de confidentialité/consentement, 1 jour pour tests de sécurité et ajustements, et potentiellement 1 jour de plus pour mise en place HTTPS et divers détails (ou cela peut être géré par l’infrastructure). Ce travail se déroule en parallèle des autres US car il impacte tout le projet transversalement.