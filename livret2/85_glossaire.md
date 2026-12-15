# Glossaire

## Les termes techniques

| Terme | Définition |
|---|---|
| API | Porte d'entrée d'un logiciel, qui permet à d'autres programmes de lui envoyer des demandes et de recevoir des réponses. |
| API REST | Façon courante d'organiser une API web : chaque ressource (un mot, un quiz, un utilisateur) a une adresse, et l'on agit dessus avec les actions standard du web (lire, créer, modifier, supprimer). |
| Backend | Partie serveur d'une application : règles métier, base de données, sécurité. L'utilisateur ne la voit pas. |
| Cache | Copie d'un résultat déjà calculé, gardée pour être réutilisée sans refaire le calcul ni repayer l'appel. |
| Commit | Enregistrement d'un ensemble de modifications du code dans Git, avec un message qui les décrit. |
| Distance de Levenshtein | Nombre de lettres à changer, ajouter ou supprimer pour passer d'un mot à un autre. |
| ESLint, Prettier | Outils qui vérifient et uniformisent l'écriture du code. |
| Express | Outil (framework) pour écrire la partie serveur d'une application web en JavaScript. |
| Framework | Ensemble d'outils et de conventions qui sert de base pour construire une application, sans repartir de zéro. |
| Frontend | Partie visible d'une application : les écrans, les boutons, ce qui s'affiche dans le navigateur. |
| Gamification | Utilisation de mécaniques de jeu (points, niveaux, badges, classements) dans une application qui n'est pas un jeu, pour motiver ses utilisateurs. |
| Git, GitHub | Git enregistre l'historique de chaque modification du code ; GitHub héberge ce code en ligne. |
| Headless | Architecture où l'interface est séparée de la partie serveur, et communique avec elle par une API. |
| Husky | Outil qui lance des vérifications automatiques avant chaque commit. |
| JavaScript | Langage de programmation du web, utilisé dans le navigateur et, avec Node.js, sur le serveur. |
| Jest | Outil pour écrire et lancer des tests automatisés en JavaScript. |
| JWT | Jeton numérique signé que le serveur remet à l'utilisateur connecté, et qui prouve son identité à chaque requête. |
| LLM | Grand modèle de langage : un modèle capable de comprendre et de produire du texte, utilisé ici pour générer des phrases et tenir une conversation. |
| MongoDB | Base de données qui enregistre les informations sous forme de documents souples, plutôt que de tableaux aux colonnes fixes. |
| Monorepo | Un seul dépôt de code qui contient plusieurs parties d'un projet, ici le frontend et le backend. |
| MySQL | Base de données qui range les informations dans des tableaux aux colonnes fixes, interrogés avec le langage SQL. |
| Node.js | Environnement qui permet d'exécuter du JavaScript sur un serveur, en dehors du navigateur. |
| OTP | Code à usage unique (*one-time password*), envoyé ici par e-mail pour se connecter. |
| PHP | Langage de programmation côté serveur, très répandu pour générer des pages web. |
| POC | Preuve de concept (*proof of concept*) : un prototype rapide qui vérifie qu'une idée fonctionne avant d'y investir du temps. |
| PWA | Application web installable sur un téléphone ou un ordinateur, comme une application classique. |
| React | Bibliothèque JavaScript pour construire des interfaces web. |
| SFCC | Salesforce Commerce Cloud, une plateforme de sites e-commerce. |
| TTS | Synthèse vocale (*text-to-speech*) : un modèle qui lit un texte à voix haute. |
| VPS | Serveur virtuel loué chez un hébergeur, sur lequel on installe et gère soi-même ses logiciels. |
| Vue.js | Framework JavaScript pour construire des interfaces web. |

Les services externes utilisés par Lexikos (Wiktionary, Azure, OpenAI, Mistral, Stripe, PayPal, OVH, Scaleway…) sont présentés dans le tableau de la partie [Les services externes](#les-services-externes).

## Le vocabulaire de Lexikos

| Terme | Définition |
|---|---|
| Jauge | Niveau de maîtrise d'un mot, de 0 à 10. Chaque mot a une jauge « écrit », qui progresse avec la mémorisation, et une jauge « oral », qui progresse avec la prononciation. |
| Kos | Monnaie premium, achetée ou obtenue en convertissant des Lexi. Elle sert notamment à recharger plus vite son énergie. |
| Lexi | Monnaie gagnée en jouant, avec un plafond par jour, ou achetée. |
| Pionnier | Testeur de la bêta. Les pionniers recevront un badge en remerciement à la fin de la bêta. |
| Saison | Classement entre joueurs, remis à zéro toutes les deux semaines. |
| Série | Nombre de jours d'activité d'affilée. |
| Souffle | Réserve d'énergie consommée par la prononciation, qui se recharge avec le temps. |
| Voix | Réserve d'énergie consommée par la conversation, qui se recharge avec le temps. |

<!-- à compléter : ajouter les termes des parties backend, frontend et méthode au fil de la rédaction (CI/CD, Docker, middleware, index…) -->
