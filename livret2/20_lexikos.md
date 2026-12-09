# Lexikos en quelques mots

Lexikos est une application web d'apprentissage du vocabulaire, que j'ai conçue et développée seul. L'utilisateur choisit les mots qu'il veut apprendre, par exemple ceux qu'il ne comprend pas devant une série en VO, et l'application les lui fait retenir grâce à des quiz, des exercices de prononciation et de conversation, le tout dans un esprit de jeu. Elle propose quatre langues (français, anglais, espagnol, allemand) et s'appuie sur son propre dictionnaire de 5,3 millions de mots.

Techniquement, c'est un frontend React et une API REST Express/Node.js avec une base MongoDB, déployés sur un VPS. Lexikos est en ligne sur **lexikos.eu**, en phase de bêta avec de vrais utilisateurs.

![Aperçu de Lexikos](images/lexikos_apercu.png)
*De gauche à droite : découverte de mots, suivi du vocabulaire, quiz, prononciation, conversation.*

# Historique du projet

```mermaid
timeline
    title Lexikos, de l'idée à la bêta
    section Les origines
        Enfance : Le jeu des petits papiers pour apprendre l'anglais
        Voyage à l'étranger : Le jeu revient, avec des points à gagner
        Avant 2018 : Premier POC en PHP / MySQL
    section Le parcours pro
        2018-2024 : Accenture, SFCC, Vue.js
        2024 : Formation Express et React, template monorepo
    section Lexikos
        Février 2025 : Premier commit
        Juin 2025 : Quiz, XP et badges, interface admin
        Septembre 2025 : Économie Lexi et Kos, Stripe et PayPal
        Février 2026 : Ouverture de la bêta, PWA
        Août 2026 : Connexion par code OTP, prononciation, découverte de mots
        Septembre 2026 : Conversation, saisons
```

## L'origine : le jeu des petits papiers

Tout à commencé en jouant à un jeu très simple en étant enfant, lorsque je devais apprendre du vocabulaire en Anglais, je prenais des bouts de papiers avec écrit d'un côté le mot en Anglais, et de l'autre côté, sa traduction en Français. Tout les petits papiers étaient pliés puis mis dans un chapeau, ensuite, je les piochais un par un et essayait de retrouver la traduction du mot écrit. C'était plutôt efficace pour mémoriser le vocabulaire.  
Plus tard, après avoir bien avancé mon parcours dans l'informatique, et lors d'un voyage à l'étranger, cette façon d'apprendre du vocabulaire s'est présentée à nouveau à moi. Cette fois-ci, un mot retrouvé faisait gagner 1 point, et à la fin du jeu, on comptait les points, et le perdant payait sa tournée. C'est à ce moment là que je me suis dit qu'il y avait peut-être quelquechose à faire pour informatiser le concept.

## Un premier POC en PHP

En revenant de voyage, j'ai bricolé un POC sur l'idée, avec les technos que j'avais apprises à l'époque, c'est à dire un petit serveur local apache qui faisait tourner phpMyAdmin pour générer dynamiquement du HTML, avec imbriqué du Javascript et du CSS. les donnnées étaient persistées dans une bdd MySQL.  
A l'époque, je n'étais pas encore un développeur professionnel, et le projet n'a pas été plus loin. Et puis les applis d'apprentissage de langues sont sorties, et je suis dis que l'idée était déjà reprise et je suis passé à autre chose, comme devenir un vrai développeur, me faire embaucher par Accenture et bosser sur des projets d'envergure.

## Pourquoi relancer le projet

### Les applis existantes ne me conviennent pas

Bien plus tard, après avoir passé un peut de temps sur les apps d'apprentissage de langue, j'ai ressenti une insatisfaction sur ce qu'on me proposait. En effet j'estime que l'utilisateur devrait être maître des mots qu'il souhaite apprendre. 

### Mon besoin : les mots inconnus des séries en VO

Cela fait longtemps que je cherche à améliorer mon Anglais. J'aime beaucoup regarder des films et des séries en version originale car j'estime que c'est mieux d'entendre les vrai voix des acteurs. Je met les sous-titre en Anglais, mais pour les sourds et malentendants, de ce fait, le mot écrit apparait au même moment que le mot est prononcé. Je trouve que c'est très important pour se faire l'oreil à la langue. ça arrive très souvent qu'il y ait des mots que je ne comprends pas.  
Un mot pas compris, je fait pause, recherche le mot dans un dictionnaire, comprends le sens de la phrase et continue. C'est bien, mais le mot n'est pas du tout mémorisé, et l'apprentissage n'avance pas beaucoup.

### Mon bagage technique : Accenture, SFCC, Vue.js

Chez Accenture, j'ai développé essentiellement en JavaScript. J'ai été formé pour maîtriser Saleforce Commerce Cloud (plateforme ecommerce), tout le développement backend se fait en JavaScript. on utilisait node.js en local pour faire tourner l'environnement de développement.  
De base, SFCC est une solution monolithique, mais, il y a eu une évolution, des fonctionnalités headless ont été proposées par l'éditeur. j'ais donc appris à maîtriser le framework frontend Vue.js qui utilise JavaScript. J'ai été séduit par cette idée de séparer les responsabilités entre le backend et le frontend. 

### Le déclic

Cela faisiait un moment que je cherchais une idée de projet perso à réaliser.  Mes compétences de développeur ayant fait un énorme bon en avant gràce à mon expérience chez Accenture, j'ai décidé de me relancer sur le projet. Les apps existantes ne me conviennent pas, qu'à cela ne tienne, je créé la mienne.  
il y a eu plein de phases, d'évolutions, de mise à jour majeures, de nouvelles idées en cours de route. je me suis passionné pendant des mois à faire avancer le projet.

## De l'usage perso à une appli ouverte

Quand j'ai commencé, il y a eu une intense réflexion sur le projet.  
Initialement, je voulais juste informatiser le jeu avec les petits papiers, uniquement pour mon usage personnel. Puis, très vite je me suis dit que cela pourrait intéresser éventuellement d'autres personnes. ça impliquait mettre en place une interface, des regles, une persistance de data. J'ai donc commencé à réfléchir à la conception.

<!-- à rédiger : faisabilité : temps, coûts, risques (C27) -->

## Les choix techniques de départ

Avant de me lancer sur Lexikos, j'ai voulu rajouter des cordes à mon arc. je me suis formé sur Express, ainsi que sur REACT.js. ça faisait longtemps que je voulais acquérir ces compétences.  
J'ai ensuite créé un template 'hello world' de projet. Il s'agit d'un monorepo avec un front REACT et une API REST Express/Node.js. L'architecture client/serveur est donc découplée. Je suis parti de ça pour initialiser le projet.  
outillage posé dès le départ : ESLint, Prettier, Husky, Jest
Concernant la bdd, j'ai utilisé mongodb. Je n'avais pas encore d'expériences sur cette solution et je voulais essayer quelquechose de nouveau pour moi.  
j'ai utilisé dès le début git et un repo github, c'est, je trouve une des choses les plus importante à maîtriser dans le quotidien d'un développeur.

<!-- à rédiger : pourquoi mongo plutôt que du SQL (C12) -->

# Les fonctionnalités

## Le dictionnaire : l'utilisateur choisit ses mots

### Quatre langues dès le départ

J'ai dans mon entourage plusieurs personnes désireuses d'apprendre une langue étrangère. je voulais que dès le départ ma solution propose plusieurs langues. Mais je ne voulais en proposer trop d'un coup pour ne pas me surcharger. Je me suis dis que 4 langues suffiraient au départ. quitte à en rajouter plus tard. Les 4 langues de base sont le Français, l'Anglais, l'Espagnol, l'Allemand. L'idée c'est que ce soit utilisable dans n'importe quelle combinaison. Par exempe, un Allemand peut y apprendre l'Espagnol. L'interface est écrite dans la langue maternelle de l'utilisateur (la landing page s'affiche dans la langue du navigateur avec un fallback sur l'anglais, puis le user sélectionne sa langue maternelle lors de la création de son compte).  
avec les 4 langues combinées, il y 5,3 Million de mots racine qui sont liés à des variations (conjugaisons, divers formes grammaticales), ainsi qu'à des traductions. Le dictionnaire installé est donc très complet.  

![Ajout d'un mot au vocabulaire](images/lexikos_ajout_mot.png)
*Recherche d'un mot dans le dictionnaire et ajout à son vocabulaire.*

<!-- à rédiger : ajouter un mot à son vocabulaire -->
<!-- à rédiger : le système qui permet de générer des listes de mots en partant d'un sujet ou d'un livre libre de droits -->

## Se connecter sans mot de passe
<!-- compétences : C26 -->

Les users n'ont pas de password à retenir. un code OTP est envoyé à l'adresse mail à chaque fois qu'un user souhaite se connecter. J'ai mis ça en place après avoir parlé à des utilisateurs que ça rebute totalement de devoir mémoriser un password, et même, c'est une pratique qui est pour certains totalement rédhibitoire. Cela à été une surprise pour moi de constater, après le retour de plusieurs utilisateurs que la façon de s'authentifier ancestrale, donc avec le couple login/password, qui est considérée comme allant de sois par les gens qui baignent dans l'informatique, ne l'est pas pour d'autres. Mais voila, il ne faut pas hésiter à inover.

<!-- à rédiger : combien de users, comment j'ai eu leurs retours (C26) -->
<!-- à rédiger : les retours via le feedback, la suppression des Word Packs jugés peu utiles (C26) -->

![Connexion par code OTP](images/lexikos_connexion_otp.png)
*Connexion sans mot de passe : le code reçu par e-mail.*

## Les activités

### activité de mémorisation.

Les mots à réviser passent en priorité, et les mots déjà maîtrisés ne reviennent que pour un contrôle de temps en temps. Les petites fautes de frappe sont tolérées. Une réponse juste fait monter la jauge 'écrit' du mot (de 0 à 10), une réponse fausse la fait baisser.

#### Le choix des mots

Sont exclus les mots en file d'attente, ceux d'une autre langue et ceux dont la jauge de progression est à 10/10 (dont le contrôle de mémoire n'est pas encore dû).
Sont gardés les mots à 10/10 à recontrôler (1/3 du quiz max), les mots presque acquis, à 8 ou 9 (1/3 max), les autres en commençant par les plus faibles (s'il en manque, le surplus des 2 premiers complète). Toute la liste est mélangée.

#### La tolérance aux fautes

La réponse est normalisée (on passe tout en minuscule, on retire les espaces au début et à la fin), puis comparée à toutes les réponses acceptées (synonymes compris).
S'il n'y a pas de correspondance, on calcule la distance de Levenshtein, c'est-à-dire le nombre de lettres à changer pour passer de la réponse au mot attendu.
Ressemblance = 1 - distance / longueur du plus long des deux mots.
Au-dessus de 80 %, la réponse est presque correcte. Par exemple, maisom pour maison donne 83 %.

#### Effet sur la jauge du mot

Correcte : +1
presque correcte : inchangé
Faux : -1 à -5 selon le niveau du mot
avec indice : une bonne réponse devient 'presque correcte', ou fausse si plus de 50% des lettres ont été révélées.

![Activité de mémorisation](images/lexikos_quiz.png)
*Une question du quiz de mémorisation et sa correction.*

### activité de prononciation.

Le choix des mots : en priorité les mots dont la jauge 'oral' est la plus basse. En mode phrase, de courtes phrases contenant le mot sont proposées.  
L'écoute : une voix lit le mot ou la phrase pour donner le modèle à imiter.  
La correction : l'élève s'enregistre, et un service d'évaluation compare chaque son à la prononciation d'un natif, puis donne une note. Une prononciation juste fait monter la jauge 'oral' du mot (de 0 à 10).  
Chaque session consomme du Souffle, une réserve d'énergie qui se recharge avec le temps, car les appels aux modèles ont un coût.

![Activité de prononciation](images/lexikos_prononciation.png)
*À gauche, la phrase à prononcer et la jauge 'oral' du mot. À droite, le résultat une fois l'élève enregistré.*

### activité de conversation.

<!-- à rédiger : la conversation -->

![Activité de conversation](images/lexikos_conversation.png)
*À gauche, le choix du type de conversation. À droite, un échange en cours dans une quête de vocabulaire : les mots déjà placés sont cochés.*

## La gamification

XP et niveaux : monter de niveau débloque des fonctionnalités.  
Série (streak) : on enchaîne les jours d'activité. Une série cassée peut être rachetée, avec des limites.  
Badges : ils sont attribués selon des seuils (nombre de quiz, mots maîtrisés…).
Saisons : un classement remis à zéro toutes les 2 semaines.

![Gamification](images/lexikos_gamification.png)
*Niveau, série, badges et classement de la saison.*

## L'économie

Les Lexi se gagnent en jouant, avec un plafond par jour. Il est également possible de les acheter avec des Euros. Kos est la monnaie premium, achetée ou obtenue en convertissant des Lexi.  

Je ne fait payer ce qui coûte et rien d'autre :  
L'activité de mémorisation est gratuite et illimitée car elle ne coute rien à faire tourner (à part quelques ressources de serveur).  
La prononciation et la conversation consomment de l'énergie, parce que chaque tour appelle un modèle payant.  
Il y a deux réserves d'énergie séparées, le Souffle et la Voix car une conversation coûte environ dix fois plus cher qu'une prononciation.  
les deux réserves d'énergie se renouvellent toutes seules avec le temps, mais il est possible d'accélérer la régénération en dépensant des Kos.  

<!-- à rédiger : la boutique -->

![La boutique](images/lexikos_boutique.png)
*La boutique : packs de Lexi et de Kos, réserves de Souffle et de Voix.*

Actuellement, la phase beta est en cours, les achats dans la boutique se font sur des comptes stripe et paypal de test. Lorsque la beta sera terminée, les véritables moyens de paiements seront ouverts et toutes les sommes achetées lors de la beta seront remises à 0 via un job. Les testeurs de la phase beta recevront un badge de pionnier qui leur permettra de générer quelques Lexi / semaine gratuitement en remerciements de leur aide apportée.  
Equilibrer une économie de jeu est difficile. Il faut que gagner soit motivant sans que ça impacte les ventes.  

anecdote de comportement d'utilisateur :  
J'avais mis dès le départ le bouton pour les pionniers pour générer des Lexi. il y avait une limite quotidienne d'une certaine somme. Certains utilisateurs allaient dans le jeu pour cliquer sur le bouton pour générer des Lexi. Et après ça, ils ne le dépensaient pas, ils utilisaient juste les fonctionnalités gratuites. Moi, je pensais que les joueurs n'allaient utiliser le bouton de génération que parcequ'ils avaient besoin de faire des achats dans le jeu (plus d'activité de prononciation par exemple), et bien non. Donc ils se sont retrouvé avec des sommes importantes de Lexi non dépensées, ça faussait complétement les statistiques autour de l'économie. En voyant ça, j'ai désactivé la fonctionnalité, ça à entrainé lors arret total de fréquentation. Amusant pour des testeurs.

<!-- à rédiger : ce que montraient les stats (nombre d'activités jouées), ce que j'en ai tiré (C26, C31) -->
<!-- à rédiger : Souffle et Voix : décidé à partir des coûts (C31) -->
<!-- à rédiger : l'analyse de l'économie de novembre : coûts, seuil de rentabilité, décisions (C27, C31, C32) -->

# Le backend

## l'architecture
<!-- compétences : C8, C19 -->

L'API REST Express est découpée en routes, controllers, services, modèles.  
Les routes définissent tous les endpoints de l'API, elles permettent de lier une URL à un controller. Elles indiquent aussi quels contrôles passer avant le controller (les middlewares) : être connecté, ne pas dépasser le nombre de requêtes autorisées.  
Les controllers coordonnent. Un controller lit la requête HTTP, appelle les bons services, puis renvoie une réponse en JSON.  
C'est dans les services que sont écrites les règles métier (calculs, décisions). Par exemple, le service answerService.js, dont le rôle est de vérifier si une réponse de quiz est correcte.  
Les modèles décrivent les collections de MongoDB, c'est aussi là que sont écrites les fonctions d'interaction avec la base de données (lecture, écriture).

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 15, "padding": 6}}}%%
flowchart LR
    client(["Frontend<br/>React"])

    subgraph routes ["Route"]
        r["POST<br/>/api/quiz/submit"]
    end

    subgraph mw ["Middlewares"]
        auth["protect<br/>(JWT)<br/>rateLimiter<br/>(quota)"]
    end

    subgraph ctrl ["Controller"]
        c["submitQuiz<br/>Answers"]
    end

    subgraph svc ["Services"]
        s1["answerService<br/>correction"]
        s2["masteryService<br/>jauges"]
        s3["gamification<br/>Service<br/>XP, badges"]
    end

    subgraph mdl ["Modèles Mongoose"]
        m1["QuizResult"]
        m2["User"]
        m3["LemmaWord"]
    end

    db[("MongoDB")]

    client -- "requête HTTP" --> r
    r --> auth --> c
    c --> s1 & s2 & s3
    s1 --> m1
    s2 --> m3
    s3 --> m2
    m1 & m2 & m3 --> db
    c -. "réponse JSON" .-> client
```
*Le trajet d'une requête dans l'API, avec l'exemple de la soumission d'un quiz.*

<!-- à rédiger : pourquoi ces couches (C8) -->
<!-- à rédiger : POO, design patterns (C8) -->
<!-- à rédiger : monolithe ou microservices, le service d'analyse des sons à part (C19) -->

## Le dictionnaire
<!-- compétences : C11, C27 -->

### Premiers POC : l'utilisateur saisit ses mots

j'ai fait des POC. Puisque le USER est maitre des mots qu'il souhaite d'apprendre (c'est vraiment le plus important pour moi), au début, le user saisissait ses couples de mots langue cible/langue maternelle, le couple était associé dans la base, mais c'était donner beaucoup trop de confiance au user sur sa capacité à ne pas faire d'erreurs de saisie ou de traduction. ce qui ne tiens pas debout car la source d'erreurs de saisies et d'erreurs suite à des incompréhensions humaines est majorée. Je me suis donc dis qu'il fallait mettre en place un controle sur les traductions, mais aussi un dictionnaire.

J'ai aussi exploré l'idée de constituer le dictionnaire petit à petit, au fil des recherches des utilisateurs, donc de connecter l'appli à une API qui retourne la traduction par rapport au mot saisi, et que le retour soit enregistré dans la bdd.  
j'ai essayé plusieurs fournisseurs de traduction proposant une entrée API. Certains étaient bien trop chères, d'autres peu précis. J'ai même envisagé serieusement de brancher une API de LLM mais les réponses n'étaient pas toujours cohérentes.  
C'était donner trop de confiance dans le retour de l'API, le temps de réponse était trop long, il aurait fallut des années pour constituer une bdd solide, et le cout d'appels API faisait exploser les couts sur le long terme.

Tout cela m'a permis de comprendre que j'avais besoin pour chaque mot saisi par le user, de savoir son PartOfSpeech (partie grammaticale, pluriel/singulier, verbe à l'infinitif/conjugué... ), ainsi que les traductions possibles.

### La solution : importer Wiktionary

A force de tester divers solutions, c'est devenu clair qu'il fallait que mon appli utilise son propre dictionnaire, présent dans la bdd, donc, requétable très rapidement. J'ai recherché les solutions openSource et ait trouvé la solution wiktionnary (licence CC BY-SA 4.0). J'ai créé un script d'importation qui télécharge les dumps dans les langues souhaitées, les parcourt entièrement et en extrait uniquement les données souhaitées pour les besoins du projet.
wiktionnary m'a permis d'importer lemmes, variantes, partOfSpeech, catégories. Le script est optimisé pendant des semaines (points de reprise, journaux, insertions par lots).

Le dictionnaire ainsi que la stack technique étant en place, j'avais des bases solides pour continuer à avancer sur le projet. 

<!-- à rédiger : les chiffres de l'import (C11) -->
<!-- à rédiger : les index (C11) -->

## L'authentification
<!-- compétences : C15 -->

L'authentification repose sur deux mécanismes : un code à usage unique (OTP) envoyé par e-mail pour se connecter, puis des jetons JWT pour rester connecté.

### La connexion par code OTP

Un nouvel utilisateur et un utilisateur déjà inscrit utilisent le même formulaire de connexion. Ils saisissent leur adresse e-mail, un code OTP à 4 chiffres est généré et leur est envoyé par e-mail. L'utilisateur a alors 10 minutes pour saisir ce code dans la deuxième partie du formulaire, avec 5 essais au maximum. Si le code est bon, l'utilisateur est connecté.  
Cette façon de faire permet de se passer de mot de passe, et elle permet aussi de vérifier que l'adresse e-mail est correcte : recevoir le code prouve que l'adresse existe et appartient bien à l'utilisateur.  
Un nouvel utilisateur qui ne saisit pas le code dans le temps imparti voit son compte supprimé automatiquement, grâce à un index TTL de MongoDB qui efface le document à l'expiration du code.

### Les jetons JWT

Une fois le code validé, l'API génère deux jetons :

- un jeton d'accès JWT, d'une durée de vie de 15 minutes. Le frontend l'ajoute à chaque requête envoyée vers une route protégée, et le middleware d'authentification `protect` le vérifie ;
- un jeton de renouvellement (refresh token), d'une durée de vie de 30 jours, stocké dans un cookie HttpOnly, donc inaccessible au JavaScript de la page.

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "messageMargin": 14, "boxMargin": 4, "noteMargin": 4, "actorMargin": 40, "height": 36}}}%%
sequenceDiagram
    autonumber
    participant F as Frontend React
    participant A as API Express
    participant DB as MongoDB
    participant M as Serveur e-mail

    F->>A: POST /api/auth/otp/request (e-mail)
    A->>DB: code à 4 chiffres, valable 10 min
    A->>M: envoi du code par e-mail
    F->>A: POST /api/auth/otp/verify (e-mail + code)
    A->>DB: code correct ? (5 essais maximum)
    A-->>F: jeton d'accès JWT (15 min)<br/>+ cookie HttpOnly refreshToken (30 jours)
```
*La connexion : le code reçu par e-mail est échangé contre les deux jetons.*

### Le renouvellement et le bannissement

Quand le jeton de 15 minutes a expiré, l'API répond par une erreur 401. Le frontend appelle alors la route de renouvellement : le cookie de 30 jours est contrôlé, et s'il est valide, un nouveau jeton de 15 minutes est généré. La requête initiale est ensuite rejouée, sans que l'utilisateur s'en aperçoive.  
Le cookie de 30 jours, lui, n'est pas renouvelé : il garde sa date d'expiration d'origine. L'utilisateur reste donc connecté sans rien faire pendant 30 jours, puis doit se reconnecter avec un nouveau code.  
Un utilisateur banni voit ses jetons de renouvellement révoqués et ne peut plus obtenir de nouveau jeton d'accès : il est renvoyé à l'écran de connexion.

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "messageMargin": 14, "boxMargin": 4, "noteMargin": 4, "actorMargin": 40, "height": 36}}}%%
sequenceDiagram
    autonumber
    participant F as Frontend React
    participant A as API Express
    participant DB as MongoDB

    rect rgba(120, 90, 160, 0.06)
    Note over F,DB: Requête protégée
    F->>A: GET /api/quiz/words<br/>Authorization: Bearer <jeton>
    A->>A: middleware protect : jeton valide ?
    A-->>F: 200 + données JSON
    end

    rect rgba(120, 90, 160, 0.06)
    Note over F,DB: Jeton expiré : renouvellement silencieux
    F->>A: requête avec un jeton expiré
    A-->>F: 401
    F->>A: POST /api/auth/refresh (cookie envoyé automatiquement)
    A->>DB: refreshToken valide ? utilisateur banni ?
    alt cookie valide
        A-->>F: nouveau jeton d'accès (15 min)
        F->>A: la requête initiale est rejouée
    else banni ou cookie expiré
        A->>DB: révocation des refreshToken
        A-->>F: 401 / 403 : retour à l'écran de connexion
    end
    end
```
*Une requête protégée, puis le renouvellement du jeton d'accès quand il a expiré.*

<!-- à rédiger : rate limit, helmet, bannissement (C15) -->
<!-- à rédiger : protection des routes admin (C15) -->
<!-- à rédiger : le jeton en localStorage et le XSS (C15) -->
<!-- à rédiger : l'OTP en Math.random, à corriger (C15) -->

## Les activités côté serveur

### prononciation

Une session de prononciation fait appel à trois modèles : un LLM pour générer les phrases, un modèle de synthèse vocale pour les lire, et un service qui juge la prononciation de l'élève.

#### La génération des phrases et des voix

Je fais appel à un modèle peu cher et qui répond vite (Mistral) pour générer le texte des phrases, qui sera prononcé par le modèle TTS. Le serveur vérifie que le mot travaillé figure bien dans chaque phrase avant de la proposer.  
Ensuite, je fais appel à un autre modèle (OpenAI) pour générer l'audio de la phrase et du mot (TTS). L'avantage, c'est que l'apprenant entend toujours la même voix. En effet, avant, j'utilisais les échantillons de voix fournis par Wiktionary, mais il y avait des problèmes de qualité et de volume. De plus, il fallait de toute façon un modèle pour générer l'audio des phrases.

#### Le cache des phrases et de leur audio

Le texte et l'audio générés sont mis en cache, pour être réutilisables par tout les joueurs : cela limite les coûts d'utilisation des modèles, et aussi les temps d'attente. Un script automatique permet même de générer le cache en avance.

Les phrases sont rangées dans la collection MongoDB `pronunciation_sentences`, avec un document par mot. Sa clé unique est le mot, la langue, la langue maternelle de l'élève et le sens du mot. Chaque mot a au plus 3 phrases et 6 tentatives de génération (une réponse du LLM peut être rejetée par la vérification).

- la tentative est réservée **avant** l'appel au LLM, par un `findOneAndUpdate` qui ne passe que si `generationAttempts` est encore sous 6, et qui l'incrémente ;
- une phrase est ajoutée par un `$push` qui ne passe que si le tableau n'est pas plein et si la phrase n'y est pas déjà.

#### Le juge de prononciation : Azure ou un modèle local
<!-- compétences : C18 -->

Pour noter la prononciation, Azure Pronunciation Assessment est le service le moins cher que j'ai trouvé : il est facturé à la seconde d'audio, environ 1 $ de l'heure, soit 0,001 $ par essai sur un mot, 6X plus pour une phrase. Les autres offres commerciales coûtent environ 4 fois plus, ou sont sur devis. Mais cet appel revient à chaque essai de chaque élève : c'est la plus grosse dépense de l'application, et il faut absolument la réduire.  
Si Azure ne répond pas, le serveur se rabat sur un modèle de transcription : il convertit l'audio en texte, puis compare ce texte au mot attendu.

Deux actions pour la réduire la facture :

- couper les silences au début et à la fin de l'enregistrement avant de l'envoyer : la durée facturée baisse de 25 % en mode mot et de 11 % en mode phrase, sans changement notable de la note ;
- tester Pronunciada, un modèle open source d'évaluation de la prononciation (anglais, français, allemand, espagnol), qui tourne dans un conteneur sur notre serveur, donc sans facturation à l'appel. Il est léger : environ 335 Mo de mémoire et 0,2 s de traitement par phrase.
Il tourne actuellement en essai invisible, en mode mot comme en mode phrase : une fois que l'élève a reçu la note d'Azure, le serveur envoie le même enregistrement à Pronunciada et enregistre sa note, sans jamais changer le verdict ni retarder la réponse. Une page d'administration compare les deux notes, de façon anonyme (ni nom, ni session, ni audio conservés). Les premiers retours me font voir que c'est plutôt cohérent avec les phrases, mais beaucoup moins pertinent avec les mots seuls.
L'idée serait de garder Azure pour les mots, et passer à Pronunciada pour les phrases, plus longues donc plus chères. La décision dépendra de ce que l'essai révélera sur de vrais élèves, et dans les trois autres langues, qui n'ont pas encore été testées.
Sur tout les modèles que j'ai pu tester, il n'y a que Azure qui est efficace sur les mots isolés.
Un autre argument aussi est de réduire le temps de traitement entre chaque question, pour éviter de trop faire attendre l'utilisateur.

### conversation

<!-- à rédiger : la conversation côté serveur -->

## Paiements et suivi des coûts
<!-- compétences : C31 -->

2 moyens de paiements sont implémentés, Stripe et Paypal. les factures PDF numérotées sont générées. Le coût de chaque appel à un modèle est enregistré, pour savoir combien coûte un utilisateur.les prix, plafonds et packs de lexi et de Kos se modifient depuis l'admin, sans redéployer.  

<!-- à rédiger : la sécurité des webhooks de paiement (C15) -->
<!-- à rédiger : le calcul du coût d'un appel (C31) -->

## Hébergement et exploitation

Déployer sur un VPS, c'était déjà pour avoir quelque chose à montrer, pour accueillir des amis testeurs qui semblaient intéressés, et il me tardait aussi de pouvoir l'utiliser moi-même depuis n'importe où. Voilà, c'était la suite naturelle des choses.  
Pour l'hébergeur, j'ai étudié plusieurs solutions possibles. Je louais déjà un VPS chez Scaleway pour mon webCV et des tests de projets perso. Mais j'ai décidé de passer chez OVH car pour le même prix, il y avait plus de mémoire, de CPU et d'espace disque. Actuellement, je paye 6,49 € par mois pour louer 4 vCPU, 8 Go de RAM, 80 Go de disque. J'ai préféré un VPS à un hébergement managé (Vercel, Render, MongoDB Atlas…) : je garde la main sur tout, j'y fais tourner les conteneurs et les tâches cron que je veux, et le coût reste fixe.    
Déployer, c'est une chose, mais je voulais mettre en place un workflow GitHub Actions (fichier YAML dans le dépôt) qui se connecte en SSH au serveur et y lance des scripts. Au début, un push sur main suffisait. Peu à peu, j'ai ajouté des tests, puis, plus tard, une préprod.  
À une époque, l'app avait besoin de plus de ressources qu'actuellement. C'était quand je testais des modèles de génération de voix (Piper) qui étaient installés localement. Cela consommait énormément de ressources pour un résultat plutôt médiocre. J'ai donc abandonné Piper pour me tourner vers les voix générées par OpenAI.

### Les services externes
<!-- compétences : C18 -->

Le VPS n'héberge pas tout : plusieurs besoins sont confiés à des services spécialisés.

| Besoin | Service | Remarques |
|---|---|---|
| Phrases d'exercice, partenaire de conversation, mots par thème, articles | Mistral (`mistral-small`, `mistral-large`) | LLM d'un fournisseur français |
| Voix de synthèse des mots, phrases et répliques | OpenAI `gpt-4o-mini-tts` | remplace Piper ; chaque clip est mis en cache et payé une seule fois |
| Note de prononciation | Azure Speech (Pronunciation Assessment) | facturé à la seconde d'audio, le premier poste de coût |
| Transcription de la voix (secours) | OpenAI `gpt-4o-mini-transcribe` | prend le relais quand Azure ne répond pas |
| Paiements | Stripe, PayPal | en mode test pendant la bêta |
| E-mails (code de connexion, relances, alertes) | Infomaniak (SMTP) | le registrar du domaine, qui gère aussi les DNS ; envoyés par `nodemailer` |
| Notifications | Web Push (clés VAPID) | standard des navigateurs, sans fournisseur payant |
| Sauvegardes hors site | Scaleway Object Storage | 15 jours de rétention, environ 0,09 € par mois ; remplace Backblaze B2 depuis octobre 2026 |
| Chat | serveur Matrix (Synapse) | sur un second VPS OVH |
| Images Docker | GitHub Container Registry | une image par version déployée |
| Sonde de disponibilité | GitHub Actions | vérifie lexikos.eu deux fois par heure |

Pourquoi ces choix? 
- Le coût : Azue est le moins chère pour noter la prononciation. Pour réduire encore la facture (facturé à la seconde d'audio envoyé), je coupe les silences au début et à la fin du fichier avant l'envoi. Je teste Pronunciada. C'est un modèle d'analyse de sons qui tourne en local, ce serait une solution alternative à Azure qui permettrait de le remplacer surtout sur l'analyse des phrases.
- la qualité : Piper donnait une prononciation différente à chaque génération, donc passé à openAI. Des services de traduction écartés car trop chères ou peu précis
- la souveraineté et le RGPD : Mistral est Français, Scaleway Européen, OVH Français.
- la résilience : Les sauvegardes sont chez un autre fournisseur que l'hébergeur.

Comment ils sont intégrés ?
- clés dans l'environnement, jamais dans le code. MISTRAL_API_KEY, AZURE_SPEECH_KEY, etc. sont écrits dans .env.
- plan B en cas de panne : Si Azure ne répond pas, la transcription openAI prends le relai.
- un service qui ne plante jamais l'appli : en cas d'échec les services renvoient null au lieu de lever une erreur.
- le coût de chaque appel est enregistré et affiché dans l'admin. ça permet de savoir combien coûte un joueur.
- un cache sur les phrases générées, ainsi que sur les voix des mots et des phrases permet de limiter les appels externes (couts et durée d'appels réduits)
- un minimum de données est envoyé. Comme le disent les mentions légales, aucune données de compte n'est transmise, l'audio n'est jamais conservé.

<!-- à rédiger : nginx et pm2 (C9) -->
<!-- à rédiger : docker et podman, le sidecar conteneurisé (C23) -->
<!-- à rédiger : ci/cd, la sonde de dispo et la veille des dépendances (C25) -->
<!-- à rédiger : le watchdog et la sonde externe (C20) -->
<!-- à rédiger : la sauvegarde de la base de données sur un hébergeur indépendant (C13) -->
<!-- à rédiger : l'incident des sauvegardes de septembre (C13) -->
<!-- à rédiger : le test de restauration (C13) -->
<!-- à rédiger : l'interface admin!!!! -->

## La conception de l'API

<!-- à rédiger : les conventions REST (C14) -->
<!-- à rédiger : swagger (C17) -->

![Documentation Swagger de l'API Lexikos](images/lexikos_swagger.png)
*La documentation OpenAPI de l'API, servie par Swagger UI.*

## Les tests

<!-- à rédiger : les tests d'intégration (C16, C34) -->
<!-- à rédiger : les tests de charge k6 (C16) -->
<!-- à rédiger : quand les tests tournent (C34) -->

# Le frontend

<!-- à rédiger : expliquer le frontend, en s'appuyant sur ../historique_frontend.md (React/Vite, refonte Lumen, i18n, PWA, SEO, responsive) -->
<!-- à rédiger : accessibilité, SEO (C1) -->
<!-- à rédiger : tailwind, responsive (C2, C3) -->
<!-- à rédiger : axios, renouvellement du jeton, socket.io (C4, C5) -->
<!-- à rédiger : Context, PWA, i18n (C6) -->
<!-- à rédiger : la page profil -->
<!-- à rédiger : les pages légales -->

# Méthode de travail

## L'environnement de développement

<!-- à rédiger : mon environnement de dev (C7) -->

## La conduite du projet

<!-- à rédiger : comment j'ai organisé le projet seul, les arbitrages comme la suppression des Word Packs (C29) -->
<!-- à rédiger : la note de cadrage des quêtes du jour (C28) -->

## Git et les pull requests

<!-- à rédiger : branches et PR (C21, C22) -->

## Qualité du code et documentation

<!-- à rédiger : eslint, prettier, husky (C33) -->
<!-- à rédiger : la doc du projet, les docs de décisions (C35) -->


