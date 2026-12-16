<h1 align="center">🚀 Space Invader</h1>

<p align="center">
  <img src="docs/media/space_1_gameplay.gif" width="560" alt="Gameplay Space Invader" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unreal_Engine_5-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white" alt="Unreal Engine 5" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Paper2D-1E90FF?style=for-the-badge" alt="Paper2D" />
  <img src="https://img.shields.io/badge/itch.io-Bientôt-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="itch.io" />
</p>

<p align="center">
  <em>Un shoot'em up spatial en 2D : esquivez, tirez et survivez à la pluie d'astéroïdes.</em>
</p>

---

## Contexte du Projet

**Space Invader** est mon **premier projet sous Unreal Engine**, réalisé lors du **TP1** de programmation avec moteur de jeu à l'**UQAC**.

🎯 **Objectif du projet :** prendre en main **Unreal Engine 5** et son architecture en **C++** (Actors, Pawns, composants, timers, collisions, UI) en créant un jeu complet de A à Z.

---

## Le Concept

Aux commandes de votre vaisseau, vous affrontez une **pluie d'astéroïdes** qui s'intensifie avec le temps.
Détruisez-les pour marquer des points, récupérez des **bonus** et tenez le plus longtemps possible avec vos **3 vies**.

---

## Fonctionnalités Principales

- 🛸 **Vaisseau nerveux** : déplacements libres, tir et **dash** avec traînée fantôme.
- ☄️ **Astéroïdes variés** : plusieurs types avec des PV aléatoires, un clignotement à l'impact, des explosions et des tremblements de caméra.
- 📈 **Difficulté progressive** : les astéroïdes apparaissent de plus en plus souvent au fil de la partie.
- 🎁 **Bonus** :
  - ❤️ **Soin** : récupère une vie.
  - 🚀 **Roquettes** : remplace les tirs par des roquettes pendant quelques secondes.
- 🏆 **Score**, menu principal et écran de mort.
- 🌌 **Fond spatial animé** en défilement continu.

---

## Aperçu

<p align="center">
  <img src="docs/media/space_2_bonus.gif" width="420" alt="Bonus et astéroïdes" />
  <img src="docs/media/space_mort.png" width="420" alt="Écran de mort" />
  <br>
  <i>Esquive et destruction d'astéroïdes · Écran de fin avec le score</i>
</p>

---

## Contrôles

| Action | Touches |
|---|---|
| Se déplacer | `Z` `Q` `S` `D` |
| Tirer | Clic gauche |
| Dash | `Espace` / Clic droit |

---

## Côté Technique

- **`ASpaceShip`** (Pawn) : déplacement, tir, dash avec cooldown, gestion des vies et des bonus.
- **`AAsteroid`** et **`ABonus`** : acteurs animés en **Paper2D (Flipbooks)**, qui se déplacent dans les limites de l'arène.
- **`AAsteroidSpawner`** et **`ABonusSpawner`** : apparitions gérées par des timers, avec une cadence qui accélère.
- **`UGI_Game`** (Game Instance) : conserve le score entre les niveaux.
- Travail en **Git** avec branches `main` / `dev`, y compris la résolution volontaire de conflits.

---

## Stack Technique

- **Moteur :** Unreal Engine 5
- **Langage :** C++ & Blueprints
- **2D :** Paper2D (Sprites & Flipbooks)
- **Versioning :** Git + Git LFS

---

## Jouer

🎮 Lien itch.io : *bientôt disponible*
