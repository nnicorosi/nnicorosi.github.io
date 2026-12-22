# Le bruit d’une note — simuler les biais de correction
<script type="text/javascript" async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML"></script>

> **Projet personnel** — décembre 2026  
> **Technologies :** Python, tkinter, simulation aléatoire  
> **Source :** *Docimologie critique* de Leclercq, Nicaise et Demeuse (2004)

Si la même copie était corrigée mille fois, obtiendrait‑on la même note ? Cette simulation met en évidence les biais de correction décrits dans l’article : on règle l’importance de chaque effet avec des curseurs, et la répartition des notes se déforme en direct.

<video controls muted playsinline preload="metadata" poster="bruit-notes/images/poster.jpg" style="width:100%;border:1px solid #ccc">
  <source src="bruit-notes/images/demo.mp4" type="video/mp4">
  Votre navigateur ne lit pas la vidéo. <a href="bruit-notes/images/demo.mp4">Télécharger la vidéo en MP4</a>.
</video>

*L’interface : réglages à gauche, répartition de 1 000 corrections d’une même copie à droite, poids de chaque effet en bas.*

---

## L’idée

Une note chiffrée est souvent lue comme une mesure du niveau d’un élève. Elle est plutôt le résultat d’une performance, à un instant donné, jugée par une personne, dans un contexte. La docimologie, l’étude des examens et de la notation, a documenté de nombreux effets qui déplacent la note sans que la copie change.

Le but est de les traduire en un modèle dont chaque intensité est réglable, pour *voir* ce qu’ils font à une note.

## Le modèle

On part d’une valeur de référence $$v$$ (une convention de calcul, pas la « vraie note » de l’élève), puis on applique quatre étapes :

1. **Bruits** : $$x = v + b_1 + b_2 + \dots + b_6$$
2. **Classe** : $$y = (1-k)\,x + k\left(10 + 3\,\frac{x-m}{s}\right)$$
3. **Tendance centrale** : $$z = 10 + (y-10)(1-t)$$
4. **Note** : arrondi de $$z$$, borné entre 0 et 20

avec $$m$$ la moyenne de la classe, $$s$$ son écart‑type, $$k$$ le poids de la comparaison avec la classe et $$t$$ la force du tassement vers 10.

| Effet | Loi | Réglage de départ |
|---|---|---|
| Sévérité du correcteur | gaussienne | 2 points |
| Instabilité du correcteur | gaussienne | 1 point |
| Contraste (copie précédente) | signe ±, ou nul | 1,5 point |
| Réputation de l’élève | signe ±, ou nul | 1 point |
| Effet de halo (présentation) | signe ±, ou nul | 0,5 point |
| Place dans la pile | uniforme | 0,5 point |

Ces réglages sont des **hypothèses**, pas des mesures. Seuls la sévérité et l’instabilité sont calés sur un ordre de grandeur de l’article (environ 2,2 points de dispersion entre 76 professeurs de français, estimés d’après le tableau de répartition).

## Un résultat

Copie de référence 11, réglages de départ, contextes tirés au hasard. Seule la classe change.

| Classe (moyenne ; écart‑type) | Médiane | 90 % des notes | Sous 10 |
|---|---|---|---|
| (10 ; 3) | 11 | 7 à 15 | 29 % |
| (8 ; 2), classe faible | 12 | 8 à 17 | 16 % |
| (14 ; 2), classe forte | 8 | 4 à 13 | **63 %** |

La même copie est sous la moyenne dans 16 % des corrections dans une classe faible, contre 63 % dans une classe forte.

---

## Le code

Le calcul (`signe`, `BRUITS`, `simuler`) est séparé de l’affichage (`Application`) : on peut tester le modèle sans fenêtre, ou changer d’interface sans réécrire les calculs. Chaque effet est une ligne de la liste `BRUITS` ; en ajouter un revient à ajouter une ligne, et son curseur apparaît tout seul. Le code source est en annexe.

---

## Ce qui m’a résisté

* **Borner une valeur.** Ma première version ne modifiait la valeur que si elle atteignait la borne. Il suffisait d’utiliser `min` et `max` sans condition.
* **L’effet de classe.** Un simple décalage ignorait la dispersion de la classe ; la formule utilise maintenant la moyenne et l’écart‑type. Avec une moyenne de 10 et un écart‑type de 3, l’effet est nul : il faut déplacer ces curseurs pour le voir.
* **L’arrondi.** Le graphique qui compare chaque effet seul reposait sur des notes arrondies à l’entier : « place dans la pile » (±0,5) paraissait nul, et Python arrondit les demis vers l’entier pair. Il faut comparer les effets avant l’arrondi.
* **L’interface.** Un curseur peut déclencher le redessin avant que la fenêtre soit entièrement construite ; un test et `after_idle` règlent le problème.

## À ne pas lui faire dire

Il s’agit d’une simulation reposant sur des hypothèses. Elle montre qu’une note isolée est une mesure incertaine d’une performance ; elle ne montre ni qu’il faut supprimer la notation, ni qu’une autre méthode serait meilleure. L’article lui‑même ne conclut pas à un rejet absolu de la notation subjective. Les limites sont détaillées dans le rapport.

## Démarche
J'ai utilisé un assistant IA pour m'aider, notamment dans le choix des formules mathématiques. En effet, j'ai eut certains problemes pour rendre ces approximations cohérantes avec le reste de l'article. 


---

## Annexes

* [Rapport du projet (PDF)](bruit-notes/annexes/rapport_bruit_notes.pdf)
* [Code source du projet (ZIP)](bruit-notes/annexes/projet_bruit_notes.zip)

Pour lancer le programme, il faut Python 3 ; `tkinter` est inclus dans la plupart des installations (sous Ubuntu : `sudo apt install python3-tk`). Depuis le dossier du ZIP décompressé :

```bash
python3 main.py
```

[Retour aux projets](../projects.md)
