# Colors Witch

[![Build](https://github.com/Btadel/ColorsWitch/actions/workflows/build.yml/badge.svg)](https://github.com/Btadel/ColorsWitch/actions/workflows/build.yml)

Jeu d'arcade en Java/JavaFX inspiré du genre « color switch » : une petite sorcière monte en sautant et ne peut traverser que les obstacles de sa couleur.

## Gameplay

- **Espace** : sauter
- **Tab** : activer/désactiver le mode test (collisions ignorées, pratique pour parcourir un niveau)

La sorcière tombe sous l'effet de la gravité et chaque saut la fait remonter. Le niveau défile vers le haut à mesure qu'elle progresse.

- **Obstacles** : carrés qui changent de couleur, cercles qui tournent, barres qui se déplacent horizontalement. Toucher un obstacle d'une autre couleur fait perdre la partie.
- **Potions** : changent la couleur de la sorcière.
- **Champignon** : l'atteindre termine le niveau et lance le suivant.

Le jeu compte 4 niveaux de difficulté croissante.

## Lancer le jeu

Prérequis : JDK 21. Maven est fourni avec le wrapper `mvnw`.

```bash
git clone https://github.com/Btadel/ColorsWitch.git
cd ColorsWitch
./mvnw clean javafx:run        # Windows : mvnw.cmd clean javafx:run
```

## Architecture

Le code suit une séparation modèle / vue / contrôleur :

| Rôle | Classes |
| --- | --- |
| Application et boucle de jeu | `ColorsWitch` (fenêtre JavaFX, `AnimationTimer`, clavier) |
| Contrôleur | `Controller` (passage d'un niveau à l'autre, saut, mode test) |
| Modèle | `Game`, `Level` et `Level1` à `Level4`, `Player`, `Obstacle` et ses sous-classes, `Item` (`Potion`, `Mushroom`) |
| Rendu | `Renderer` et ses implémentations (`PlayerRenderer`, `SquareRenderer`, `ImageRenderer`, `AnimationRenderer`, ...) |

Chaque entité calcule sa position dans `tick(dt)` à partir du temps écoulé, ce qui rend le mouvement indépendant du nombre d'images par seconde. Les collisions sont déléguées à chaque élément du niveau via `handleCollision`.

## Technologies

Java 21, JavaFX 21 (Canvas, AnimationTimer), Maven.
