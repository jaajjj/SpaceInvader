# Space Invader

Mon premier jeu sous Unreal Engine 5, fait en C++ avec Paper2D pour le TP1 du cours de programmation avec moteur de jeu à l'UQAC.

<img src="docs/media/space_1_gameplay.gif" width="560" alt="Space Invader en jeu" />

Le TP servait à prendre en main l'architecture C++ d'Unreal (Actors, Pawns, composants, timers, collisions, UI) en faisant un jeu complet, du menu jusqu'à l'écran de fin. C'est aussi sur ce projet que j'ai appris à bosser avec Git et des branches main et dev.

On pilote un vaisseau au milieu d'astéroïdes qui arrivent de plus en plus vite. Chaque astéroïde détruit rapporte des points, et la partie se termine quand on a perdu ses trois vies.

Ce que j'ai mis dedans :

- un dash avec une traînée pour passer entre les rochers
- des astéroïdes de plusieurs tailles avec des PV aléatoires, un flash à l'impact, des explosions et des secousses de caméra
- deux bonus, le soin qui rend une vie et les roquettes qui remplacent les tirs quelques secondes

La fréquence d'apparition suit la formule `10 + √(7 × secondes)`.

<img src="docs/media/space_2_bonus.gif" width="420" alt="Esquive d'astéroïdes" /> <img src="docs/media/space_mort.png" width="420" alt="Écran de fin" />

Jouable sur Windows via itch.io : https://imas-01.itch.io/space-invader
