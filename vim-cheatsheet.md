# Vim — aide-mémoire et exercices

Objectif : éditer sans la souris, et atteindre ta vitesse d'avant en 2-3 mois.

**Règle d'or** : n'apprends que quelques commandes à la fois. Une commande n'est « acquise » quand tu la tapes sans réfléchir.

## Mise en place

- [ ] Installer Vim : `winget install vim.vim` (ou Neovim : `winget install Neovim.Neovim`)
- [ ] Faire `vimtutor` en entier (30 min), puis le refaire 2-3 fois sur 3 semaines
- [ ] Installer l'extension **VSCodeVim** dans VS Code pour garder l'autocomplétion
- [ ] Remapper `Caps Lock` en `Esc` (PowerToys → Keyboard Manager), ou utiliser `jk` en mode insertion :

```vim
" dans ~/.vimrc (Windows : %USERPROFILE%\_vimrc)
inoremap jk <Esc>
set number
set relativenumber
set ignorecase
set smartcase
set incsearch
```

## Niveau 1 — Survivre (semaines 1-2)

| Touche | Action |
|--------|--------|
| `i` | Insérer avant le curseur |
| `a` | Insérer après le curseur |
| `Esc` | Revenir en mode normal |
| `h` `j` `k` `l` | Gauche, bas, haut, droite |
| `w` / `b` / `e` | Mot suivant / mot précédent / fin de mot |
| `0` / `^` / `$` | Début de ligne / premier caractère non vide / fin de ligne |
| `gg` / `G` | Début / fin du fichier |
| `x` | Supprimer le caractère sous le curseur |
| `dd` | Supprimer (couper) la ligne |
| `yy` | Copier la ligne |
| `p` / `P` | Coller après / avant |
| `u` / `Ctrl+r` | Annuler / refaire |
| `o` / `O` | Nouvelle ligne en dessous / au-dessus, en mode insertion |
| `A` / `I` | Insérer en fin / en début de ligne |
| `:w` `:q` `:wq` `:q!` | Sauvegarder, quitter, les deux, quitter sans sauvegarder |

### Exercices de la semaine 1

- [ ] Réécrire ton `carnet-de-bord.md` uniquement au clavier, sans les flèches ni la souris
- [ ] Atteindre n'importe quelle ligne de ton README avec `gg`, `G`, `j`, `k` uniquement
- [ ] Faire `vimtutor` chapitres 1 et 2

### Exercices de la semaine 2

- [ ] Ajouter 5 lignes au carnet avec `o`, `A`, `I` sans jamais utiliser les flèches
- [ ] Déplacer 3 lignes avec `dd` puis `p`
- [ ] Faire `vimtutor` chapitres 3 et 4

## Niveau 2 — Le langage de Vim (semaines 3-4)

Vim se parle en **verbe + objet** : `d` (supprimer), `c` (changer), `y` (copier), `v` (sélectionner) suivis d'un mouvement ou d'un objet.

| Commande | Effet |
|----------|-------|
| `dw` | Supprimer jusqu'au mot suivant |
| `d$` ou `D` | Supprimer jusqu'à la fin de ligne |
| `cw` | Changer le mot (supprime et passe en insertion) |
| `ciw` | Changer le mot entier sous le curseur |
| `ci"` | Changer ce qu'il y a entre guillemets |
| `ci(` / `ci{` / `ci[` | Changer le contenu des parenthèses / accolades / crochets |
| `dap` | Supprimer le paragraphe entier |
| `yiw` | Copier le mot |
| `3dd` | Supprimer 3 lignes (un nombre devant multiplie la commande) |
| `5j` | Descendre de 5 lignes |
| `v` / `V` | Sélection par caractères / par lignes |
| `>` / `<` | Indenter / désindenter la sélection |
| `.` | **Répéter la dernière modification** |

### Exercices des semaines 3-4

- [ ] Prends une de tes solutions de problème d'algorithme, change tous les noms de variables avec `ciw` et `.`
- [ ] Remplace le contenu de 5 chaînes entre guillemets avec `ci"`
- [ ] Supprime puis recrée le corps d'une fonction avec `ci{`
- [ ] Refais `vimtutor` en entier, plus vite

## Niveau 3 — Naviguer vite (semaines 5-8)

| Commande | Effet |
|----------|-------|
| `/mot` puis `n` / `N` | Chercher, occurrence suivante / précédente |
| `*` / `#` | Chercher le mot sous le curseur, vers l'avant / l'arrière |
| `f<c>` / `t<c>` | Aller sur / juste avant le prochain caractère `<c>` dans la ligne |
| `;` / `,` | Répéter `f` ou `t`, dans le même sens / dans le sens inverse |
| `%` | Sauter à la parenthèse ou accolade correspondante |
| `{` / `}` | Paragraphe précédent / suivant |
| `Ctrl+d` / `Ctrl+u` | Demi-page vers le bas / le haut |
| `zz` | Centrer l'écran sur le curseur |
| `:%s/ancien/nouveau/g` | Remplacer partout dans le fichier |
| `:%s/ancien/nouveau/gc` | Idem, avec confirmation à chaque occurrence |
| `:e fichier` | Ouvrir un fichier |
| `Ctrl+w` puis `s` / `v` | Diviser la fenêtre horizontalement / verticalement |
| `Ctrl+w` puis `h` `j` `k` `l` | Passer d'une fenêtre à l'autre |

### Exercices des semaines 5-8

- [ ] Sans quitter le clavier, parcourir un fichier de 100 lignes avec `/`, `*`, `}` et `%`
- [ ] Renommer une variable dans tout un fichier avec `:%s///gc`
- [ ] Ouvrir deux fichiers côte à côte et copier une fonction de l'un à l'autre
- [ ] Jouer 15 min à **vim-adventures.com** une fois par semaine

## Niveau 4 — Gagner du temps (mois 3 et plus)

| Commande | Effet |
|----------|-------|
| `qa` … `q` | Enregistrer une macro dans le registre `a` |
| `@a` puis `@@` | Rejouer la macro, puis rejouer la dernière |
| `10@a` | Rejouer la macro 10 fois |
| `"+y` / `"+p` | Copier vers / coller depuis le presse-papiers système |
| `Ctrl+v` | Sélection en bloc (colonnes) |
| `gv` | Resélectionner la dernière sélection |
| `:g/motif/d` | Supprimer toutes les lignes contenant `motif` |
| `:norm A;` | Ajouter `;` à la fin des lignes sélectionnées |
| `m<lettre>` puis `'<lettre>` | Poser un repère, y revenir |
| `Ctrl+o` / `Ctrl+i` | Revenir / avancer dans l'historique des sauts |

### Exercices du mois 3

- [ ] Écrire une macro qui reformate 20 lignes d'un coup
- [ ] Utiliser la sélection en bloc pour ajouter un préfixe à une colonne de lignes
- [ ] Passer une séance complète d'algo avec VSCodeVim, sans une seule fois la souris

## Aide-mémoire pour AZERTY

Quelques symboles sont moins confortables sur un clavier AZERTY (`[`, `]`, `{`, `}`, `\`, `` ` ``, `~`). Ne change pas ta disposition de clavier, mais :

- Si une commande te gêne, entraîne-la 10 fois d'affilée puis laisse faire le temps
- Pour les remaps que tu utilises souvent, ajoute-les dans ton `.vimrc`

## Suivi

Chaque dimanche, ajoute une ligne à `carnet-de-bord.md` :

- Commandes Vim maîtrisées cette semaine :
- Commandes encore pénibles :
- Objectif de la semaine prochaine :
