# Trottinette freestyle

Version : 1.0.0 (2026-12-25)

*Ancien nom : Trottinette Freestyle.*

Skatepark 3D : whips, barspins, flips et grinds en trottinette freestyle.

**▶ Démo en ligne : [https://yoannservices.github.io/trottinette-freestyle/](https://yoannservices.github.io/trottinette-freestyle/)**

## Fonctionnalités

- Skatepark en béton : quarters, vert de 3,2 m, mini rampe, funbox, kickers, escalier avec main courante, rails et ledges
- Figures : bunny hops, tailwhips, heelwhips, barspins, flips, grinds, manuals, combos
- Modes Ride libre et Session de 2 minutes, livre des figures et défis du park
- Meilleurs scores (`localStorage`)

## Commandes

### Touches de base

- Z S Q D / flèches : pousser, freiner, tourner
- C : caméra
- R : replacer
- Échap : pause

### Touches du jeu

- Espace : saut (maintenir puis relâcher)
- Maj : manual · E : revert
- En l’air Q D : rotations · S / Z : flips
- J U : whips · K I : barspins · L : no-hander
- Rails : arriver dans l’axe · Q D équilibre
- B : livre des figures · H : aide en jeu
- Manette : RT pousser · LT freiner · A saut · en l'air stick gauche rotations et flips · stick droit barre et socle · B sans les mains · RB manual · LB revert · croix grabs · Y caméra · X respawn · Start pause

## Lancer en local

Aucune installation : ouvrez `index.html` dans un navigateur, ou servez le dossier `public/web/` :

```bash
npx --yes http-server . -p 5180 -c-1 -o
```

puis http://localhost:5180/loisirs/trottinette-freestyle/

## Structure

- `index.html`, `style.css`
- `js/main.js` : boucle et interface
- `js/park.js` : le skatepark
- `js/rider.js` : physique du rider
- `js/tricks.js` : figures et score

## À savoir

Touches indiquées en AZERTY. En QWERTY : W A S D. Les flèches marchent aussi.

## Technologies

HTML, CSS et JavaScript ; rendu 3D avec [Three.js](https://threejs.org/) r186 (chargé depuis un CDN par `assets/three-compat.js`). Sans étape de build.

---

Fait partie de [Mes Projets](https://yoannservices.github.io/) · [Portfolio](https://yoannservices.github.io/portfolio/) · par [@yoannservices](https://github.com/yoannservices)

## Fiche technique

- **Menus (2026-12-22)** : pause = Continuer, Recommencer, Réglages, Écran titre. Titre = Jouer, Réglages, Quitter (retour à l'index du site, `data-quit` ou `window.quitterJeu()`) ; point de départ et mode après « Jouer ». Règle commune : `Loisirs\prive\REGLES-WEB.md`, « Menus ».
- **Objets de décor** (2026-12-22) : kit commun `assets/props-kit.js`, plus de cube nu : bancs, lampadaires, membres du pilote arrondis.

Résumé de ce que fait le code, tenu à jour à chaque modification : le lire suffit pour vérifier une information sans relire tout le jeu.

- **Trottinette** : `assets/models/kick-scooter.glb` (`js/main.js`).
- **Caméras (C)** : Poursuite (distance 4,3, hauteur 1,6), Large (7,8 ; 2,8), Proche (2,9 ; 1,15) ; clic gauche + glisser = orbite autour du rider.
- **Sauvegarde** : clés préfixées `trottfs:` (dont `trottfs:vol`, volume 0-100).
- **DA** : revue d’architecture et de photo de skate. Décor 3D en plein écran, voile sombre en dégradé, colonne de texte étroite en Archivo (chasse serrée pour les titres), gris béton, blanc, noir, un seul accent discret `--accent` (#d6a72e) sur le bouton principal et la sélection. Aucune rotation, aucune image, aucun motif répété. Fichiers : `index.html` (écrans et HUD), `style.css`.
- **Menus** : accueil (`#menu-start`, cinq actions), pause (`#menu-pause`, bouton `#pause-btn` dans le HUD), résultats, livre des figures (tableau), commandes (`#panel-controls`), réglages (`#panel-settings`). Les réglages de qualité écrivent dans `assets/quality.js`, comme `perf.js`.

## Crédits des modèles 3D

Véhicules réels sous licence CC-BY (Sketchfab) : auteurs et licences dans `assets/models/CREDITS.md`.


## Interface (2026-12-11)
Thème sombre et calme (bloc daté à la fin de la feuille de style).
