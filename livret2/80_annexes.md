# Annexe A : les fonctionnalités en détail

## L'activité de mémorisation

Les mots à réviser passent en priorité, et les mots déjà maîtrisés ne reviennent que pour un contrôle de temps en temps. Les petites fautes de frappe sont tolérées. Une réponse juste fait monter la jauge « écrit » du mot (de 0 à 10), une réponse fausse la fait baisser.

### Le choix des mots

Sont exclus les mots en file d'attente, ceux d'une autre langue, et ceux dont la jauge est à 10/10 et dont le contrôle de mémoire n'est pas encore dû.  
Le quiz est composé ainsi : au plus un tiers de mots à 10/10 à recontrôler, au plus un tiers de mots presque acquis (8 ou 9), et le reste en mots plus faibles, en commençant par les plus faibles. S'il n'y a pas assez de mots faibles, les deux premières catégories peuvent dépasser leur tiers pour compléter. Toute la liste est ensuite mélangée.

### La tolérance aux fautes

La réponse est normalisée (tout en minuscules, sans espaces au début ni à la fin), puis comparée à toutes les réponses acceptées, synonymes compris.  
S'il n'y a pas de correspondance, on calcule la distance de Levenshtein, c'est-à-dire le nombre de lettres à changer pour passer de la réponse au mot attendu.  
Ressemblance = 1 - distance / longueur du plus long des deux mots.  
Au-dessus de 80 %, la réponse est presque correcte. Par exemple, « maisom » pour « maison » donne 83 %.

### L'effet sur la jauge du mot

| Réponse | Effet |
|---|---|
| correcte | +1 |
| presque correcte | inchangée |
| fausse | -1 à -5 selon le niveau du mot |
| avec indice | une bonne réponse devient « presque correcte », ou fausse si plus de 50 % des lettres ont été révélées |

## L'activité de prononciation

- **Le choix des mots** : en priorité les mots dont la jauge « oral » est la plus basse. En mode phrase, de courtes phrases contenant le mot sont proposées.
- **L'écoute** : une voix lit le mot ou la phrase pour donner le modèle à imiter.
- **La correction** : l'utilisateur s'enregistre, et un service d'évaluation compare chaque son à la prononciation d'un natif, puis donne une note. Une prononciation juste fait monter la jauge « oral » du mot (de 0 à 10).
- **L'énergie** : chaque session consomme du Souffle, une réserve d'énergie qui se recharge avec le temps, car les appels aux modèles ont un coût.

## L'activité de conversation

<!-- à rédiger : la conversation en détail -->
