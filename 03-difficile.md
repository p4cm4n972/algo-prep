# Phase 3 — Le difficile et le system design (mois 6-8)

**Objectif** : maîtriser la programmation dynamique et les structures avancées, et introduire le system design.

**Critère de sortie** : tu résous un *medium* en 25-30 min sans indice dans la plupart des cas, et tu peux conduire un entretien de system design simple de bout en bout.

## Mois 6 — Programmation dynamique

La DP est le sujet le plus dur : prends le temps. Toujours la même démarche :
1. définir l'**état** (que représente `dp[i]` ?) ;
2. écrire la **transition** ;
3. fixer les **cas de base** ;
4. d'abord en récursif + mémoïsation, puis en itératif.

### DP 1D

- Climbing Stairs (révision)
- House Robber
- House Robber II
- Longest Palindromic Substring
- Decode Ways
- Coin Change
- Maximum Product Subarray
- Word Break
- Longest Increasing Subsequence

### DP 2D

- Unique Paths
- Longest Common Subsequence
- Edit Distance (*hard*, en fin de bloc)
- Target Sum
- Partition Equal Subset Sum

## Mois 7 — Greedy, intervalles, structures avancées

### Greedy

- Maximum Subarray
- Jump Game
- Jump Game II
- Gas Station
- Hand of Straights

### Intervalles

- Insert Interval
- Merge Intervals
- Non-overlapping Intervals
- Meeting Rooms II

### Tries

- Implement Trie (Prefix Tree)
- Design Add and Search Words Data Structure
- Word Search II (*hard*)

### Union-Find et graphes avancés

- Number of Connected Components in an Undirected Graph
- Graph Valid Tree
- Redundant Connection
- Network Delay Time (Dijkstra)
- Cheapest Flights Within K Stops

## Mois 8 — System design et consolidation

**Ton avantage** : tu as déjà plus de 10 ans d'expérience fullstack. Appuie-toi dessus pour raconter des décisions d'architecture réelles.

### Lecture

- [ ] *Designing Data-Intensive Applications* : réplication, partitionnement, transactions, cohérence, files de messages

### Cas classiques à traiter (1 par semaine environ)

- [ ] Raccourcisseur d'URL
- [ ] Système de chat / messagerie
- [ ] Cache distribué
- [ ] Fil d'actualité (news feed)

### Cadre pour chaque cas

1. Clarifier les exigences (fonctionnelles et non fonctionnelles)
2. Estimer l'ordre de grandeur de charge et de stockage
3. Dessiner l'architecture haut niveau
4. Détailler le schéma de données et les API
5. Discuter des goulots d'étranglement et des compromis

### Consolidation des algorithmes

- [ ] Une séance par semaine consacrée à refaire des problèmes DP / graphes ratés
