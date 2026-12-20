# Le Désert interdit — un jeu coopératif en Java

> **Projet de POGL (L3)** — Université Paris‑Saclay, avril 2026  
> **Réalisé en binôme avec :** Deniz Demirer (tout le projet a été fait à deux, environ 75 heures)  
> **Technologies :** Java, Swing, architecture modèle‑vue‑contrôleur, pixel art fait main

Adaptation du jeu coopératif *Forbidden Desert* : les joueurs sont coincés dans le désert et doivent retrouver les quatre pièces d’un vaisseau (moteur, boussole, hélice, cristal solaire) en gérant leur eau, le sable qui s’accumule et la tempête qui se rapproche.

<video controls muted playsinline preload="metadata" poster="desert-interdit/images/plateau.png" style="width:100%;border:1px solid #ccc">
  <source src="desert-interdit/images/partie.mp4" type="video/mp4">
  Votre navigateur ne lit pas la vidéo. <a href="desert-interdit/images/partie.mp4">Télécharger la partie en MP4</a>.
</video>

*Une partie à deux joueurs : configuration, déplacements, et capacité spéciale de la Météorologue.*

---

## Le jeu en bref

* **Un plateau 5 × 5** de tuiles retournées au fil de l’exploration, avec l’œil de la tempête au centre. Une tuile peut cacher de l’eau, un tunnel, un équipement, un indice ou la piste de décollage.
* **Six rôles**, chacun avec une capacité spéciale : Archéologue, Alpiniste, Explorateur, Météorologue, Navigatrice, Porteuse d’eau.
* **Six équipements** rangés dans un inventaire : bouteille d’eau, lanceur de dunes, jetpack, bloqueur de sable, lunettes solaires, boussole temporelle.
* **Sept boutons d’action** : déplacer, creuser, révéler, donner, ramasser, capacité spéciale, fin du tour.
* **Un niveau de tempête réglable** au départ, de 2 à 6.

<table>
<tr>
<td style="width:50%"><img src="desert-interdit/images/setup.png" alt="Écran de configuration de la partie"><br><em>Configuration : noms, rôles et niveau de tempête.</em></td>
<td style="width:50%"><img src="desert-interdit/images/plateau.png" alt="Plateau de jeu en cours de partie"><br><em>Le plateau : jauge de tempête en haut, pièces du vaisseau à gauche, panneaux joueurs à droite.</em></td>
</tr>
</table>

---

## Architecture

Le modèle a été pensé avant d’écrire la première ligne : un diagramme de classes (environ trois heures de réflexion) a guidé le début du projet. L’interface a tout changé. Nous découvrions Swing, et la classe `GameWindow` a atteint plus de 1500 lignes avant que nous la découpions selon le schéma modèle‑vue‑contrôleur.

```
com.ForbiddenDesert
├─ board, cards, equipment, game, part, players, role   (modèle)
├─ interfaceGraphique                                   (vue)
│   ├─ panels : BoardPanel, PlayerPanel, StormBar, WaterBar, PartSlots
│   └─ GameWindow, SetupWindow1
├─ controller : GameController, EquipmentController     (contrôleurs)
└─ test
```

<details>
<summary>Diagrammes de classes : première version et version finale</summary>
<p><img src="desert-interdit/images/diagramme-v1.png" alt="Diagramme de classes, première version"><br><em>Première version : le modèle seul, sans vue ni contrôleur.</em></p>
<p><img src="desert-interdit/images/diagramme-final.png" alt="Diagramme de classes, version finale"><br><em>Version finale, avec la vue et les contrôleurs.</em></p>
</details>

### Les choix de conception

* **Des enums pour les types.** `TileType`, `CardType` et `EquipmentType` rendent le code plus lisible et les comparaisons triviales, par exemple au moment de dessiner une tuile.
* **Des classes abstraites pour `Equipment` et `Role`.** Chaque équipement redéfinit `use()`, chaque rôle `applySpecialAction`. Nous étions partis sur un enum de rôles avec des `switch` ; nous avons tout refait, car le résultat était bien plus clair.
* **Une classe par responsabilité d’affichage.** `BoardPanel` dessine tuiles, pions, sable et pièces ; `PlayerPanel` existe en un exemplaire par joueur ; `StormBar`, `WaterBar` et `PartSlots` gèrent chacun leur jauge. `GameWindow` n’a plus qu’à les assembler.
* **Deux contrôleurs.** `GameController` gère déplacements, creusage, révélation des tuiles, dons, fin de tour et cartes tempête ; `EquipmentController` gère l’usage des équipements et leurs dialogues. Quand une erreur survient, on sait où chercher.
* **Les cartes tempête en liste.** Elle contient exactement les cartes du vrai jeu, ce qui donne `draw` et `peek`, indispensables à la boussole temporelle et à la Météorologue. Les équipements, eux, sont tirés au hasard dans une liste qui ne se vide jamais.

---

## Trois mécaniques dont nous sommes fières

**Les indices.** Quand un joueur dévoile une tuile indice, `drawTile` trace une ligne verticale ou horizontale dans la couleur de la pièce concernée. Une fois les deux indices trouvés, un point apparaît sur la tuile de la pièce (`drawPartDot`). Une fois la pièce ramassée, son emplacement s’allume dans `PartSlots`.

**Les déplacements par directions.** `handleMove` vérifie d’abord tous les cas impossibles (œil de la tempête, tuile bloquée, etc.), puis `getDirection` calcule la direction entre la tuile courante et la tuile visée, et `Players.move` met la position à jour.

**Les capacités des rôles.** La Météorologue, par exemple, choisit entre regarder et réorganiser les cartes tempête (une action pour toutes les cartes du tour) ou réduire leur nombre (une action par carte retirée).

<p style="text-align:center"><img src="desert-interdit/images/capacite.png" alt="Dialogue de capacité spéciale de la Météorologue" style="max-width:85%"><br><em>La Météorologue choisit sa capacité.</em></p>

---

## Ce qui nous a résisté

* **La Navigatrice et les tunnels.** Quand elle déplace un joueur sur un tunnel, nous le faisons toujours continuer tout droit, faute d’avoir tranché ce que la règle voulait dire.
* **Le niveau de tempête.** Il ne va pas de 6 mais de 11 à 13 selon le nombre de joueurs.
* **Les tests.** Nous avions un test par classe du modèle ; la refonte de l’arborescence en a rendu plusieurs caducs et nous les avons retirés. Le jeu a surtout été vérifié en jouant, et c’est la première chose que nous améliorerions.
* **Les règles elles‑mêmes.** Certaines (le don d’eau gratuit, la portée de l’Alpiniste) ne nous sont apparues que tard, en en discutant avec nos camarades.

## Notre démarche

Nous avons tout fait ensemble, en nous retrouvant très régulièrement. Les images sont du **pixel art dessiné par nos soins** (la tuile tempête, des cercles imbriqués, a demandé une formule mathématique que nous avons ensuite codée). Nous avons appris Swing dans la documentation, sur des forums et dans deux séries de vidéos. Un assistant IA nous a servi de tuteur, jamais de rédacteur : « aide‑moi, mais ne donne pas la réponse » pour découper `GameWindow`. Les commentaires du code sont de nous, parce que commenter, c’est montrer qu’on a compris.

<p style="text-align:center"><img src="desert-interdit/images/assets.png" alt="Tuiles en pixel art" style="max-width:20rem"><br><em>Les tuiles en pixel art.</em></p>

---

## Annexes

* [Rapport du projet (PDF)](desert-interdit/annexes/Rapport_POGL.pdf)
* [Code source du projet (ZIP)](desert-interdit/annexes/projet_pogl.zip)

Pour lancer le jeu, il faut un JDK 17 ou plus. Depuis la racine du projet décompressé :

```bash
mkdir -p out
javac -d out $(find src -name "*.java" -not -path "src/com/ForbiddenDesert/test/*")
java -cp out com.ForbiddenDesert.interfaceGraphique.SetupWindow1
```

*Projet étudiant non officiel, inspiré de* Forbidden Desert *de Matt Leacock (Gamewright). Les visuels du jeu sont des créations originales.*

[Retour aux projets](../projects.md)
