# Phase 2 — Les patterns (mois 3-5)

**Objectif** : reconnaître les familles de problèmes. Mélange *easy* et *medium*.

**Règle** : un pattern à la fois, 8 à 10 problèmes avant de passer au suivant.

**Critère de sortie** : face à un *medium* inconnu, tu identifies le pattern probable en moins de 5 minutes et tu en tires une approche.

## Mois 3 — Two pointers, sliding window, recherche binaire avancée

### Two pointers

- 3Sum
- Container With Most Water
- Trapping Rain Water (en fin de bloc, c'est un *hard*, essaie sans pression)

### Sliding window

- Best Time to Buy and Sell Stock (revu sous cet angle)
- Longest Substring Without Repeating Characters
- Longest Repeating Character Replacement
- Permutation in String
- Minimum Window Substring (*hard*, en fin de bloc)

### Recherche binaire avancée

- Find Minimum in Rotated Sorted Array
- Search in Rotated Sorted Array
- Koko Eating Bananas
- Time Based Key-Value Store

## Mois 4 — Arbres, tas, backtracking

### Arbres

- Level Order Traversal (BFS sur arbre)
- Binary Tree Right Side View
- Validate Binary Search Tree
- Kth Smallest Element in a BST
- Lowest Common Ancestor of a BST
- Construct Binary Tree from Preorder and Inorder Traversal

### Tas (heap / priority queue)

- Kth Largest Element in an Array
- Last Stone Weight
- K Closest Points to Origin
- Find Median from Data Stream (*hard*)

### Backtracking

- Subsets
- Permutations
- Combination Sum
- Word Search
- Palindrome Partitioning

## Mois 5 — Graphes

- Number of Islands (DFS/BFS sur grille)
- Max Area of Island
- Clone Graph
- Pacific Atlantic Water Flow
- Rotting Oranges (BFS multi-sources)
- Course Schedule (tri topologique, détection de cycle)
- Course Schedule II
- Surrounding Regions

## Mini-checklist de reconnaissance

| Indice dans l'énoncé | Pattern probable |
|----------------------|------------------|
| Tableau trié, paire ou triplet | Two pointers |
| Sous-chaîne / sous-tableau contigu optimal | Sliding window |
| « Trouver le minimum/maximum qui satisfait… » | Recherche binaire sur la réponse |
| Top K, k-ème plus grand | Tas |
| « Toutes les combinaisons / permutations » | Backtracking |
| Grille ou réseau, plus court chemin non pondéré | BFS |
| Explorer des composantes connexes | DFS / BFS |
| Dépendances entre tâches | Tri topologique |

## Fin de phase

- [ ] Refaire 15 problèmes au hasard du carnet, de mémoire, chronométrés (30 min max)
