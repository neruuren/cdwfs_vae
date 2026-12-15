# Lexikos en quelques mots

Lexikos est une application web d'apprentissage du vocabulaire. C'est un projet personnel, que je fais évoluer en fonction des retours de ses utilisateurs. Son principe : l'utilisateur choisit lui-même les mots qu'il veut apprendre, par exemple ceux qu'il ne comprend pas devant une série en version originale, et l'application l'aide à les retenir. Ses fonctionnalités principales :

- **un dictionnaire** de 5,3 millions de mots en quatre langues (français, anglais, espagnol, allemand), dans lequel l'utilisateur choisit ses mots ;
- **trois activités** : un quiz de mémorisation, des exercices de prononciation notés, et des conversations orales avec un partenaire virtuel ;
- **une dimension de jeu** : des points, des niveaux, des séries de jours et un classement entre joueurs.

Lexikos est en ligne sur **lexikos.eu**. Il est en bêta fermée : un petit groupe de testeurs, recrutés dans mon réseau, l'utilise et me fait part de ses retours avant l'ouverture au public. Les choix techniques sont présentés plus loin, et les termes techniques sont expliqués dans le [glossaire](#glossaire) en fin de livret.

![Aperçu de Lexikos](images/lexikos_apercu.png)
*De gauche à droite : découverte de mots, suivi du vocabulaire, quiz, prononciation, conversation.*

# Historique du projet

```mermaid
timeline
    title Lexikos, de l'idée à la bêta
    section Les origines
        Enfance : Le jeu des petits papiers
        Voyage à l'étranger : Le même jeu, à plusieurs, avec des points
        Avant 2018 : Premier prototype en PHP / MySQL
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

Tout a commencé par un jeu très simple. Quand j'étais à l'école et que je devais apprendre du vocabulaire d'anglais, on m'aidait à réviser de cette façon. On écrivait sur des petits papiers le mot anglais d'un côté et sa traduction en français de l'autre, on les pliait et on les mettait dans un chapeau. Quelqu'un piochait un papier, me lisait le mot, et je devais retrouver la traduction. C'était plutôt efficace pour mémoriser le vocabulaire.

Bien plus tard, alors que j'avais déjà bien avancé dans mon parcours en informatique, j'ai retrouvé ce jeu lors d'un voyage à l'étranger. Le principe était le même, mais cette fois il y avait plusieurs apprenants. Une nouvelle règle est alors apparue : chaque mot retrouvé rapportait un point, on comptait les points à la fin de la partie, et le perdant payait sa tournée. C'est à ce moment-là que je me suis dit qu'il y avait quelque chose à faire pour informatiser le concept.

Lexikos reprend ces deux versions du jeu. Comme la personne qui piochait les papiers, l'application choisit les mots et met l'apprenant au défi : c'est la **mémorisation**. Comme lors du voyage, elle compte les points et compare les joueurs : c'est la **motivation par le jeu** (points d'expérience, niveaux, classement).

## Un premier prototype en PHP

En rentrant de voyage, j'ai bricolé un POC, c'est-à-dire un prototype rapide qui sert à vérifier qu'une idée fonctionne, avant d'y investir plus de temps. Je l'ai fait avec les technologies que je connaissais à l'époque : un petit serveur web sur mon ordinateur, des pages générées en PHP, un peu de JavaScript et de CSS pour l'interface, et une base de données MySQL pour enregistrer les mots.  
Je n'étais pas encore développeur professionnel, et le projet n'est pas allé plus loin. Puis les applications d'apprentissage des langues se sont multipliées, je me suis dit que l'idée était déjà prise, et je suis passé à autre chose : devenir développeur, être embauché chez Accenture et travailler sur des projets d'envergure.

## Pourquoi relancer le projet

### Mon besoin : les mots inconnus des séries en VO

Cela fait longtemps que je cherche à améliorer mon anglais. J'aime regarder des films et des séries en version originale, pour entendre la vraie voix des acteurs. J'active les sous-titres en anglais destinés aux sourds et malentendants : le mot écrit apparaît au moment où il est prononcé, ce qui habitue l'oreille à la langue. Il arrive que je ne comprenne pas un mot.  
Quand c'est le cas, je mets en pause, je cherche le mot dans un dictionnaire, je comprends la phrase et je reprends. Mais le mot n'est pas mémorisé, et l'apprentissage n'avance pas beaucoup.

### Ce que proposent les applications existantes
<!-- compétences : C26 -->

Bien plus tard, après avoir passé du temps sur les applications d'apprentissage des langues, j'ai ressenti une insatisfaction. Je les ai comparées sur les points qui comptaient pour moi.

| Application | L'utilisateur choisit ses mots | Motivation par le jeu | Prononciation notée | Modèle de prix |
|---|---|---|---|---|
| Duolingo | non, impossible d'ajouter ses propres mots | forte | partielle | gratuit avec publicité, abonnement |
| Babbel | non, cours structurés | faible | partielle | abonnement |
| Memrise | non, listes toutes faites | moyenne | peu | gratuit limité, abonnement |
| ELSA Speak | non, impossible d'ajouter ses propres mots | moyenne | oui, c'est son point fort | abonnement |
| **Lexikos** | **oui, à partir d'un dictionnaire contrôlé** | **forte** | **oui** | **gratuit, achats ponctuels** |

Avec toutes ces applications, je me retrouvais à apprendre des mots qui ne m'intéressaient pas. L'approche d'ELSA Speak sur la prononciation est intéressante, mais là non plus je ne pouvais pas choisir mes mots. J'estime que l'utilisateur devrait être maître des mots qu'il souhaite apprendre : c'est le positionnement de Lexikos.

### Mon bagage technique : Accenture, SFCC, Vue.js

Chez Accenture, j'ai développé essentiellement en JavaScript. J'ai été formé à Salesforce Commerce Cloud (SFCC), une plateforme de sites e-commerce dont toute la partie serveur s'écrit aussi en JavaScript. En local, on utilisait Node.js pour faire tourner l'environnement de développement.  
À l'origine, SFCC est une solution monolithique : la partie serveur et l'interface sont liées. L'éditeur a ensuite proposé de les séparer (on parle de « headless »), et j'ai appris Vue.js, un framework pour construire des interfaces en JavaScript. J'ai été séduit par cette idée de séparer les responsabilités entre le serveur (le backend) et l'interface (le frontend).

### Le déclic

Je cherchais depuis un moment une idée de projet personnel. Mes compétences avaient fait un énorme bond en avant chez Accenture, j'ai donc décidé de me relancer sur le projet. Les applications existantes ne me convenaient pas ? Qu'à cela ne tienne, j'allais créer la mienne.  
Le projet a connu beaucoup de phases, de nouvelles idées et de refontes en cours de route, et je me suis passionné pendant des mois pour le faire avancer.

## De l'usage perso à une appli ouverte

Au départ, je voulais simplement informatiser le jeu des petits papiers pour mon usage personnel. Très vite, je me suis dit que cela pourrait intéresser d'autres personnes. Cela impliquait une vraie interface, des règles de jeu, des comptes utilisateurs et un enregistrement durable des données. J'ai donc commencé à réfléchir à la conception.

## Étudier le besoin
<!-- compétences : C26 -->

Mon propre usage était le point de départ, mais il ne suffisait pas : il fallait vérifier que d'autres personnes avaient le même besoin, et comprendre ce qu'elles attendaient.

### Des prospects issus de mon réseau

J'ai identifié des prospects issus de mon réseau, désireux d'apprendre une langue étrangère, mais pas tous la même. C'est ce qui m'a conduit à proposer plusieurs langues dès le départ, utilisables dans n'importe quelle combinaison : un germanophone peut y apprendre l'espagnol, par exemple. Pour ne pas me surcharger, je me suis limité à quatre langues : français, anglais, espagnol et allemand, quitte à en ajouter plus tard.

### Un entretien de groupe : la connexion sans mot de passe

J'étais déjà conscient du problème : autour de moi, j'ai de nombreux exemples de personnes pour qui trouver un mot de passe est une galère. Souvent, elles utilisent le même partout, avec quelques variantes, et le tout est noté sur un papier ou dans un fichier Excel non sécurisé.

Lors d'une soirée avec des amis, utilisateurs aguerris sans être informaticiens, j'ai orienté la conversation sur ce qui leur plaît et leur déplaît dans les outils qu'ils utilisent tous les jours. Un point est revenu avec force : devoir créer et retenir un mot de passe les rebute, et pour certains c'est même rédhibitoire. Ils abandonnent une inscription plutôt que d'inventer un mot de passe de plus.

Ce qui m'a surpris, c'est l'ampleur du rejet. Pour quelqu'un qui baigne dans l'informatique, le couple identifiant et mot de passe va de soi : les informaticiens utilisent des coffres-forts à mots de passe, une pratique qui n'est pas du tout répandue chez les utilisateurs que j'ai questionnés. Je me suis demandé si le mot de passe était vraiment nécessaire, et j'en ai conclu qu'on pouvait très bien s'en passer. Cette pratique se répand d'ailleurs : certains grands sites web l'ont déjà adoptée. Le code reçu par e-mail, habituellement utilisé comme second facteur d'authentification, devient le facteur principal et unique.

J'ai donc supprimé le mot de passe : pour se connecter, l'utilisateur saisit son adresse e-mail et reçoit un code à usage unique (code OTP). Il ne faut pas hésiter à innover, même sur ce qui semble aller de soi. Le fonctionnement technique est détaillé dans la partie [L'authentification](#l-authentification).

### Le questionnaire aux testeurs

<!-- à compléter : questionnaire Google Forms envoyé en décembre 2026 aux testeurs : nombre de réponses, résultats principaux (raisons des abandons, activités préférées, avis sur la connexion par code, disposition à payer), un ou deux graphiques, et ce que j'en ai décidé -->

## La bêta fermée
<!-- compétences : C26, C31 -->

J'ai d'abord ouvert Lexikos à un cercle restreint de testeurs, recrutés parmi ma famille et mes amis : des personnes faciles à solliciter, de bonne volonté pour m'aider et me donner leur avis. Le but est de corriger et d'ajuster l'application avant de l'ouvrir au public.

J'ai vite appris une leçon : beaucoup acceptaient pour me faire plaisir, venaient une fois, puis ne revenaient plus. Or je cherche des utilisateurs sur la durée, les seuls qui peuvent donner des retours pertinents. Aujourd'hui, je ne propose de tester Lexikos qu'aux personnes qui veulent réellement enrichir leur vocabulaire dans une langue.

| Indicateur, au 27 novembre 2026 | Valeur |
|---|---|
| Testeurs inscrits | 11 |
| Testeurs actifs sur les 30 derniers jours | 4 |
| Testeurs réguliers (plus de 30 quiz) | 3 |
| Testeurs qui ont arrêté après 2 ou 3 quiz | 5, dont 2 inscrits en novembre |
| Quiz joués | 135, avec un score moyen de 84 % |
| Sessions de prononciation / de conversation | 5 / 0 |

Ces chiffres sont modestes, et ils m'apprennent déjà plusieurs choses :

- les testeurs utilisent presque uniquement le quiz de mémorisation. La prononciation et la conversation restent marginales, pour une raison que je n'avais pas anticipée : certains ne sont presque jamais seuls, et craignent de gêner les personnes autour d'eux en prononçant des phrases à voix haute ;
- plusieurs testeurs ont décroché après quelques quiz, ce qui confirme la leçon sur le recrutement. Le questionnaire doit permettre d'en savoir plus.

<!-- à compléter : raisons des abandons d'après le questionnaire -->

### Ce que j'ai fait des retours

Les retours me parviennent par trois canaux : un formulaire intégré à l'application, qui joint automatiquement le navigateur et la taille d'écran (5 retours à ce jour : 2 sur l'ergonomie, 1 bug sur l'autorisation du micro, 2 suggestions), les échanges directs avec les testeurs, et le questionnaire. Chaque retour du formulaire a donné lieu à un correctif.

Les retours peuvent aussi conduire à supprimer une fonctionnalité. Les Word Packs étaient des listes de mots par thème, constituées automatiquement à partir des catégories du dictionnaire. Je les trouvais moi-même bancales : certaines catégories regroupaient beaucoup trop de mots, et certains mots proposés avaient une traduction sans rapport avec le thème de la catégorie. Deux testeurs n'ont absolument pas été convaincus et n'ont plus rejoué. Ces retours ont confirmé mon impression, et j'ai supprimé la fonctionnalité. Elle a été remplacée par la découverte de mots : l'utilisateur choisit un thème ou un texte, l'application lui propose des mots, et il coche ceux qu'il veut garder.

# Les fonctionnalités

Cette partie présente les fonctionnalités dans les grandes lignes. Leur fonctionnement détaillé (règles de choix des mots, tolérance aux fautes, calcul des jauges) est décrit en [annexe A](#annexe-a-les-fonctionnalites-en-detail).

## Le dictionnaire : l'utilisateur choisit ses mots

L'utilisateur cherche un mot dans le dictionnaire et l'ajoute à son vocabulaire. L'interface est affichée dans sa langue maternelle : la page d'accueil s'affiche dans la langue du navigateur (en anglais par défaut), puis l'utilisateur choisit sa langue maternelle en créant son compte.  
Avec les quatre langues réunies, le dictionnaire compte 5,3 millions de mots racine (la forme de base d'un mot, comme l'infinitif d'un verbe ou le singulier d'un nom), reliés à leurs variantes (conjugaisons, pluriels…) et à leurs traductions.

![Ajout d'un mot au vocabulaire](images/lexikos_ajout_mot.png)
*Recherche d'un mot dans le dictionnaire et ajout à son vocabulaire.*

<!-- à rédiger : le système qui permet de générer des listes de mots en partant d'un sujet ou d'un livre libre de droits -->

## Se connecter sans mot de passe

L'utilisateur n'a pas de mot de passe à retenir : à chaque connexion, il reçoit un code par e-mail. Ce choix est né d'échanges avec des utilisateurs, notamment lors d'un [entretien de groupe](#un-entretien-de-groupe-la-connexion-sans-mot-de-passe).

![Connexion par code OTP](images/lexikos_connexion_otp.png)
*Connexion sans mot de passe : le code reçu par e-mail.*

## Les activités

Lexikos propose trois activités. Chaque mot a deux jauges de progression, de 0 à 10 : la mémorisation fait progresser la jauge « écrit », la prononciation la jauge « oral ».

- **La mémorisation** : un quiz où l'on traduit ses mots. Les mots à réviser passent en priorité, les mots acquis reviennent de temps en temps pour un contrôle, et les petites fautes de frappe sont tolérées. (C'est le jeu des petits papiers, informatisé).
- **La prononciation** : une voix lit le mot ou une courte phrase, l'utilisateur s'enregistre, et un service d'évaluation compare sa prononciation à celle d'un natif.
- **La conversation** : un dialogue oral avec un partenaire virtuel, dans lequel il faut placer ses mots.

![Activité de mémorisation](images/lexikos_quiz.png)
*Une question du quiz de mémorisation et sa correction.*

![Activité de prononciation](images/lexikos_prononciation.png)
*À gauche, la phrase à prononcer et la jauge « oral » du mot. À droite, le résultat une fois l'utilisateur enregistré.*

![Activité de conversation](images/lexikos_conversation.png)
*À gauche, le choix du type de conversation. À droite, un échange en cours dans une quête de vocabulaire : les mots déjà placés sont cochés.*

<!-- à rédiger : la conversation, en quelques lignes -->

## La gamification

La gamification consiste à reprendre des mécaniques de jeu (points, niveaux, récompenses, compétition) dans une application qui n'est pas un jeu, pour donner envie d'y revenir. Dans Lexikos, c'est l'héritage de la version à plusieurs du jeu des petits papiers, celle où l'on comptait les points :

- **l'expérience et les niveaux** : chaque activité rapporte des points d'expérience, et monter de niveau débloque des fonctionnalités ;
- **la série** : le nombre de jours d'activité d'affilée. Une série cassée peut être rachetée, dans certaines limites ;
- **les badges** : ils récompensent des étapes (nombre de quiz joués, de mots maîtrisés…) ;
- **les saisons** : un classement entre joueurs, remis à zéro toutes les deux semaines, pour qu'un nouvel arrivant puisse rattraper les autres joueurs ;
- **les quêtes** : des objectifs du jour et de la semaine, qui incitent les joueurs à prolonger leur session quotidienne.

![Gamification](images/lexikos_gamification.png)
*Niveau, série, badges et classement de la saison.*

## L'économie
<!-- compétences : C27, C31 -->

### L'objectif : que Lexikos finance ses propres frais

Mon objectif n'est pas d'en tirer un revenu, mais que Lexikos couvre ses propres frais :

- les frais fixes : le serveur loué chez OVH (6,49 € par mois), le nom de domaine, les sauvegardes chez Scaleway, et les frais liés à mon statut d'auto-entrepreneur (la cotisation foncière des entreprises, ou CFE, et le compte bancaire) ;
- les appels aux modèles, qui augmentent avec le nombre de joueurs ;
- sur chaque vente, les commissions des moyens de paiement (environ 6,5 % chez Stripe et 10 % chez PayPal sur un pack de 5 €) et les cotisations sociales d'auto-entrepreneur (environ 21 à 25 % du chiffre d'affaires). Il reste ainsi environ 0,72 € net par euro encaissé.

<!-- à compléter : total mensuel des frais fixes (l'analyse donne ~15 € de frais fixes hors VPS, et ~16 € de frais actuels : à vérifier) -->

### Le principe : ne faire payer que ce qui coûte

- La mémorisation est gratuite et illimitée, car elle ne coûte presque rien à faire tourner.
- La prononciation et la conversation consomment de l'énergie, car chaque échange appelle un modèle payant. Il y a deux réserves d'énergie séparées, le Souffle et la Voix, car une conversation coûte environ dix fois plus cher qu'une prononciation. Elles se rechargent seules avec le temps.
- Deux monnaies circulent dans le jeu : les Lexi se gagnent en jouant (avec un plafond par jour) ou s'achètent ; les Kos, la monnaie premium, s'achètent ou s'obtiennent en convertissant des Lexi. Ils permettent notamment de recharger plus vite son énergie.

![La boutique](images/lexikos_boutique.png)
*La boutique : packs de Lexi et de Kos, réserves de Souffle et de Voix.*

Pendant la bêta, les achats passent par des comptes Stripe et PayPal de test, sans argent réel. À la fin de la bêta, les vrais paiements seront ouverts, les soldes remis à zéro, et les testeurs recevront un badge de pionnier en remerciement.

### La méthode : mesurer le coût de chaque appel

Le coût de chaque appel à un modèle est enregistré en base de données : le service appelé, la durée d'audio ou le nombre de mots traités, et le coût estimé. Le 1er novembre 2026, j'ai analysé ces données pour répondre à trois questions : combien coûte un joueur, à partir de combien de joueurs Lexikos s'autofinance, et quels réglages changer.

### Les résultats

- **Coût par activité** : une session de mémorisation ne coûte rien, une session de prononciation environ 0,011 $, une conversation environ 0,035 $. La note de prononciation est le premier poste de coût.
- **Coût total depuis septembre 2026** : 2,26 $.
- **Seuil d'autofinancement** : environ 250 joueurs actifs par mois, en faisant l'hypothèse que 1 % d'entre eux dépense 15 € par mois et si la prononciation et la conversation restent peu utilisées. Si elles deviennent l'usage principal, le coût des joueurs gratuits dépasse les revenus : c'est le paramètre qui décide de tout.
- **L'usage actuel de la voix** : les testeurs utilisent peu la prononciation et la conversation, notamment parce qu'ils n'osent pas parler à voix haute quand ils ne sont pas seuls. C'est ce qui maintient le coût bas aujourd'hui.
- **Limite** : avec une poignée de testeurs et des paiements de test, la bêta ne permet pas encore de mesurer le comportement d'achat. Ces résultats reposent sur des coûts mesurés et des comportements supposés.

### Les décisions

- La conversation gratuite est limitée à une par jour.
- Des passes de 30 jours, achetés en Kos, permettent de pratiquer davantage la prononciation ou la conversation.
- De nouveaux achats en Lexi (avatars, protection de la série) donnent un usage à la monnaie gagnée en jouant.
- Une page d'administration suit le coût par joueur actif et la part de joueurs qui utilisent la voix.

### Un comportement inattendu

Dès le départ, les pionniers disposaient d'un bouton pour obtenir gratuitement des Lexi, avec une limite par jour. Je pensais qu'ils l'utiliseraient au moment de faire un achat, par exemple pour plus de prononciation. En réalité, certains venaient cliquer sur le bouton, puis ne dépensaient rien et utilisaient seulement les fonctionnalités gratuites. Ils accumulaient des Lexi, ce qui faussait complètement les statistiques de l'économie. J'ai désactivé le bouton, ce qui a entraîné un arrêt total de leur fréquentation. Amusant, pour des testeurs ! Équilibrer une économie de jeu est difficile : gagner doit rester motivant, sans rendre l'achat inutile.

## Une démarche d'innovation continue

La connexion sans mot de passe n'est pas un cas isolé. Tout au long du projet, j'ai suivi la même démarche : partir d'un problème, tester plusieurs pistes, mesurer, puis décider.

Pour repérer de nouvelles pistes, je me tiens informé en continu : je reçois des résumés d'articles qui me tiennent au courant des évolutions techniques.

| Problème | Ce que j'ai fait | Décision |
|---|---|---|
| Le mot de passe rebute certains utilisateurs | observations autour de moi, entretien de groupe | connexion par code reçu par e-mail |
| Trouver des traductions fiables à moindre coût | saisie libre, API de traduction, LLM | import du dictionnaire libre Wiktionary |
| Proposer des listes de mots par thème | Word Packs construits à partir des catégories du dictionnaire, écartés après les retours des testeurs | découverte de mots : l'utilisateur choisit un thème ou un texte, puis coche les mots qu'il garde |
| Une voix de synthèse de qualité | voix de Wiktionary, Piper installé sur le serveur | voix générées par OpenAI, mises en cache |
| Le coût de la note de prononciation | comparaison des services | Azure, avec suppression des silences : -25 % de durée facturée sur un mot, -11 % sur une phrase |
| Réduire encore ce coût | Pronunciada, un modèle libre installé sur le serveur, testé en parallèle d'Azure | essai en cours |
| La plupart des utilisateurs que je connais naviguent sur leur smartphone | publication sur les stores d'applications, écartée car elle demande du temps de développement supplémentaire | application web installable (PWA) : une icône sur l'écran d'accueil, sans barre d'adresse, comme une application |

Chacune de ces décisions est détaillée dans la partie technique.

# Les choix techniques de départ

Avant de me lancer, j'ai voulu ajouter des cordes à mon arc : je me suis formé à Express, un outil pour écrire la partie serveur en JavaScript avec Node.js, et à React, une bibliothèque pour construire des interfaces. Cela faisait longtemps que je voulais acquérir ces compétences.  
J'ai ensuite créé un modèle de projet minimal, réunissant dans un même dépôt de code (un « monorepo ») une interface React et une API REST Express. Une API est la porte d'entrée du serveur : l'interface lui envoie des requêtes (« donne-moi les mots à réviser », « enregistre cette réponse ») et reçoit des données en retour. L'interface et le serveur sont ainsi indépendants l'un de l'autre. C'est de ce modèle que je suis parti pour lancer Lexikos.  
J'ai mis en place dès le départ des outils qui garantissent la qualité du code : ESLint et Prettier pour le style, Husky pour lancer des vérifications automatiques avant chaque commit (l'enregistrement d'une modification dans Git), Jest pour les tests automatisés.  
Pour la base de données, j'ai choisi MongoDB. Je n'avais pas encore d'expérience sur cette solution, et je voulais essayer quelque chose de nouveau.  
J'ai utilisé Git et un dépôt GitHub dès le premier jour : garder l'historique de chaque modification est, selon moi, l'une des choses les plus importantes à maîtriser au quotidien pour un développeur.

<!-- à rédiger : pourquoi mongo plutôt que du SQL (C12) -->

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

<!-- à rédiger : comment j'ai organisé le projet seul, les arbitrages (C29) ; renvoyer à la suppression des Word Packs, racontée dans « La bêta fermée » -->
<!-- à rédiger : la note de cadrage des quêtes du jour (C28) -->

## Git et les pull requests

<!-- à rédiger : branches et PR (C21, C22) -->

## Qualité du code et documentation

<!-- à rédiger : eslint, prettier, husky (C33) -->
<!-- à rédiger : la doc du projet, les docs de décisions (C35) -->


