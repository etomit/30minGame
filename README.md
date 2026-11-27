# 30minGame : Esquive

Petit jeu d'arcade qui tourne dans le navigateur. Tu pilotes un avion au-dessus d'une ville de nuit et tu esquives les balles qui arrivent par la droite. Une seule balle touchée et la partie est perdue.

![Capture d'écran du jeu : l'avion à gauche, des balles qui arrivent, la ville en parallaxe](docs/capture.png)

## Commandes

| Touche | Action |
| --- | --- |
| Flèche haut / Flèche bas | Monter / descendre |
| Espace (après une défaite) | Rejouer |
| Bouton « Redémarrer » | Recommencer une partie |

## Règles

- Chaque balle esquivée rapporte 100 points.
- Les balles accélèrent à mesure que le score monte, jusqu'à aller deux fois plus vite qu'au début.
- Le jeu se met en pause quand tu quittes la fenêtre ou l'onglet, et reprend à ton retour.

## Lancer le jeu

Aucune installation : clone le dépôt puis ouvre `index.html` dans ton navigateur.

```sh
git clone https://github.com/etomit/30minGame.git
cd 30minGame
```

Tu peux aussi le servir en local, par exemple avec `python3 -m http.server`, puis ouvrir <http://localhost:8000>.

## Technique

- HTML5 Canvas 2D et JavaScript sans framework, sans dépendance ni étape de build.
- Boucle de jeu avec `requestAnimationFrame`, déplacements calculés selon le temps écoulé entre deux images.
- Décor en parallaxe sur quatre plans (deux couches de nuages, ville lointaine, ville proche) qui défilent à des vitesses différentes.

| Fichier | Contenu |
| --- | --- |
| `index.html` | La page et le canvas de 800 × 600 |
| `jeu.js` | L'avion, les balles, le score, les collisions et les commandes |
| `fond.js` | Le ciel et le décor en parallaxe |
| `*.png` | Les images de l'avion, des balles et du décor |
