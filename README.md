<div align="center">

<img src="docs/media/space_1_gameplay.gif" width="560" alt="Space Invader en jeu" />

# Space Invader

**Un shoot'em up spatial en 2D, et mon tout premier jeu sous Unreal Engine.**

<img src="https://img.shields.io/badge/Unreal_Engine-5.8-3B2F63?style=flat-square&logo=unrealengine&logoColor=white" alt="Unreal Engine 5.8" />
<img src="https://img.shields.io/badge/C++-3B2F63?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Paper2D-3B2F63?style=flat-square" alt="Paper2D" />
<img src="https://img.shields.io/badge/UQAC-TP1-8E7CC3?style=flat-square" alt="UQAC TP1" />

[Le projet](#le-projet) &nbsp;|&nbsp; [Le jeu](#le-jeu) &nbsp;|&nbsp; [Aperçu](#aperçu) &nbsp;|&nbsp; [Jouer](#jouer)

</div>

<br>

## Le projet

Space Invader est le **TP1** du cours de programmation avec moteur de jeu. Le but était de prendre en main Unreal Engine et son architecture C++ (Actors, Pawns, composants, timers, collisions, interface) en réalisant un jeu complet du menu à l'écran de fin.

C'est aussi le projet où j'ai appris à travailler avec Git et des branches `main` / `dev`, conflits compris.

## Le jeu

On pilote un vaisseau au milieu d'une pluie d'astéroïdes qui s'intensifie avec le temps. Chaque astéroïde détruit rapporte des points, et la partie s'arrête quand les trois vies sont perdues.

<table>
<tr>
<td width="33%" valign="top">

**Le vaisseau**

Déplacement libre, tir continu et un dash avec une traînée fantôme pour se faufiler entre les rochers.

</td>
<td width="33%" valign="top">

**Les astéroïdes**

Plusieurs tailles, des PV aléatoires, un flash à chaque impact, des explosions et des secousses de caméra.

</td>
<td width="33%" valign="top">

**Les bonus**

Le soin rend une vie. Les roquettes remplacent les tirs pendant quelques secondes.

</td>
</tr>
</table>

La cadence d'apparition suit la courbe `10 + √(7 × secondes)` : le jeu reste calme au début, puis devient vite intense.

## Aperçu

<table>
<tr>
<td width="50%"><img src="docs/media/space_2_bonus.gif" width="100%" alt="Esquive d'astéroïdes" /></td>
<td width="50%"><img src="docs/media/space_mort.png" width="100%" alt="Écran de fin" /></td>
</tr>
<tr>
<td align="center"><sub>Esquive et destruction d'astéroïdes.</sub></td>
<td align="center"><sub>L'écran de fin, avec le score.</sub></td>
</tr>
</table>

## Jouer

Le jeu est disponible gratuitement sur itch.io, en version Windows.

<div align="center">
<a href="https://imas-01.itch.io/space-invader"><img src="https://img.shields.io/badge/itch.io-Jouer_gratuitement-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Jouer sur itch.io" /></a>
</div>

<br>

<div align="center">
<sub>Sami Hajadi | UQAC 2026</sub>
</div>
