# 🔍 Générateur de Labyrinthe + Algorithme A\*

## Description du Projet

Ce projet est une application web interactive qui combine la génération procédurale de labyrinthes avec l'algorithme de recherche de chemin A* (A-Star). L'application permet de générer automatiquement des labyrinthes de différentes tailles et de visualiser en temps réel comment l'algorithme A* trouve le chemin le plus court entre le point de départ et d'arrivée.

## 🎯 Fonctionnalités

### Génération de Labyrinthe

- **Génération procédurale** : Création automatique de labyrinthes uniques
- **Tailles multiples** : Support pour les grilles 21×21, 31×31, et 41×41
- **Interface intuitive** : Sélection facile de la taille via un menu déroulant
- **Régénération** : Possibilité de créer un nouveau labyrinthe à tout moment

### Algorithme A\* (A-Star)

- **Pathfinding intelligent** : Trouve le chemin optimal entre deux points
- **Visualisation en temps réel** : Animation étape par étape de l'exploration des nœuds
- **Contrôles interactifs** :
  - Démarrage de la recherche de chemin
  - Pause/Reprendre l'animation
  - Réinitialisation complète
  - Contrôle de la vitesse d'animation

### Interface Utilisateur

- **Design moderne** : Interface élégante avec polices personnalisées
- **Responsive** : Adaptation aux différentes tailles d'écran
- **Contrôles intuitifs** : Boutons clairs et ergonomiques
- **Feedback visuel** : Couleurs distinctes pour les différents états des cellules

## 🏗️ Structure du Projet

```
PathFinding-perso/
├── AlgoAStar.html      # Page principale de l'application
├── styleAStar.css      # Styles et mise en forme
├── Node.js             # Classe Node pour représenter les nœuds
├── AStarAlgo.js        # Implémentation de l'algorithme A*
├── script.js           # Générateur de labyrinthe (MazeGenerator)
├── main.js             # Classe principale (PathfindingDemo)
└── README.MD           # Documentation du projet
```

## 🔧 Architecture Technique

### Classes Principales

#### `Node`

- Représente un nœud/cellule dans la grille
- Stocke les coûts G, H, F pour l'algorithme A\*
- Gère les relations parent-enfant pour la reconstruction du chemin

#### `AstarAlgo`

- Implémentation complète de l'algorithme A\*
- Gestion des listes ouverte et fermée
- Calcul heuristique (distance de Manhattan)
- Support pour la visualisation avec délais
- Fonctionnalités de pause/reprise

#### `MazeGenerator`

- Génération procédurale de labyrinthes
- Gestion de l'interface utilisateur pour la grille
- Définition automatique des points de départ et d'arrivée
- Rendu visuel de la grille

#### `PathfindingDemo`

- Orchestration de l'ensemble de l'application
- Intégration du générateur de labyrinthe et de l'algorithme A\*
- Gestion des événements utilisateur
- Contrôle de l'animation et de la visualisation

## 🎨 Visualisation

L'application utilise un système de couleurs pour représenter les différents états :

- **Murs** : Cases noires (obstacles)
- **Chemins libres** : Cases blanches/claires
- **Point de départ** : Marquage spécial (généralement vert)
- **Point d'arrivée** : Marquage spécial (généralement rouge)
- **Nœuds explorés** : Cases colorées pendant l'exploration
- **Chemin optimal** : Tracé du chemin final trouvé

## 🚀 Comment Utiliser

1. **Ouvrir l'application** : Lancez `AlgoAStar.html` dans votre navigateur
2. **Choisir la taille** : Sélectionnez la dimension du labyrinthe (21×21, 31×31, ou 41×41)
3. **Générer le labyrinthe** : Cliquez sur "Génerer un nouveau labyrinthe"
4. **Lancer A\*** : Cliquez sur "Trouver le Chemin" pour démarrer l'algorithme
5. **Contrôler l'animation** : Utilisez les boutons Pause/Reprendre et ajustez la vitesse
6. **Réinitialiser** : Cliquez sur "Réinitialiser" pour recommencer

## 🎓 Objectifs Pédagogiques

Ce projet démontre :

- **Algorithmes de graphes** : Implémentation pratique de A\*
- **Structures de données** : Utilisation de listes, files de priorité
- **Programmation orientée objet** : Organisation modulaire du code
- **Visualisation d'algorithmes** : Rendu temps réel des étapes d'exécution
- **Interface utilisateur** : Création d'applications interactives en JavaScript

## 🛠️ Technologies Utilisées

- **HTML5** : Structure de la page
- **CSS3** : Styling et animations
- **JavaScript (ES6+)** : Logique applicative et algorithmes
- **Google Fonts** : Typographies personnalisées

---

_Projet développé dans le cadre de la formation CDA (Concepteur Développeur d'Applications)_
