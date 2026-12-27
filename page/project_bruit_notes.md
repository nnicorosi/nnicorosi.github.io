# Le bruit d’une note — simuler les biais de correction
<script type="text/javascript" async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML"></script>

> **Projet personnel** — décembre 2026  
> **Technologies :** Python, tkinter, simulation aléatoire  
> **Source :** *Docimologie critique* de Leclercq, Nicaise et Demeuse (2004)

Si la même copie était corrigée mille fois, obtiendrait‑on la même note ? Cette simulation met en évidence les biais de correction décrits dans l’article : on règle l’importance de chaque effet avec des curseurs, et la répartition des notes se déforme en direct.

<video controls muted playsinline preload="metadata" poster="bruit-notes/images/poster.jpg" style="width:100%;max-width:680px;border:1px solid #ccc">
  <source src="bruit-notes/images/demo.mp4" type="video/mp4">
  Votre navigateur ne lit pas la vidéo. <a href="bruit-notes/images/demo.mp4">Télécharger la vidéo en MP4</a>.
</video>

*L’interface : les réglages à gauche, la répartition des notes à droite, avec la moyenne et l’écart‑type σ.*

---

## L’idée

Une note chiffrée est souvent lue comme une mesure du niveau d’un élève. Elle est plutôt le résultat d’une performance, à un instant donné, jugée par une personne, dans un contexte. La docimologie, l’étude des examens et de la notation, a documenté de nombreux effets qui déplacent la note sans que la copie change.

Le but est de traduire ces effets dans un modèle dont chaque intensité est réglable, pour *voir* ce qu’ils font à une note. Ce n’est pas une expérience sur de vrais élèves : c’est une illustration, qui repose sur des hypothèses.

## Le modèle

Le programme est organisé autour de trois classes :

* le **correcteur**, avec une sévérité (un décalage fixe, propre à chaque correcteur), une incertitude (un bruit qui change à chaque correction) et une matière ;
* l’**élève**, avec un effet de halo (présentation, allure) et une réputation ;
* la **classe**, avec le niveau de la classe et celui de l’établissement.

Pour une copie de valeur de référence $$v$$ (une convention de calcul, pas la « vraie note » de l’élève), la note est calculée ainsi :

1. $$v$$ + sévérité du correcteur + bruit gaussien d’écart‑type égal à l’incertitude
2. + halo + réputation de l’élève
3. + niveau de la classe + niveau de l’établissement
4. **ancre** : si la copie précédente était plus forte, la note perd 0,6 ; si elle était plus faible, elle gagne 0,87
5. arrondi au quart de point, borné entre 0 et 20

## Caler le modèle sur l’article

L’article donne peu de chiffres exploitables, et le plus difficile a été de les relier aux paramètres du modèle.

* **La dispersion entre correcteurs.** Les notes de 76 professeurs pour une même composition de français ont un écart‑type d’environ 2,19 points (calculé à partir du tableau de répartition de l’article). Cette valeur mélange sévérité et incertitude : j’ai choisi de la répartir à 80 % / 20 %, ce qui donne 1,96 et 0,98. **C’est une hypothèse**, pas un résultat de l’article.
* **Les matières.** L’article indique combien de correcteurs il faut pour atteindre une fidélité de 0,99. La formule de Spearman‑Brown, inversée, donne la fidélité d’un seul correcteur, donc une dispersion relative par matière (par exemple 1,27 fois celle du français pour la philosophie, 0,4 fois pour les mathématiques).
* **Le contraste.** Les valeurs 0,6 et 0,87 viennent d’une expérience de l’article sur une échelle à 5 niveaux ; je les ai utilisées telles quelles comme des points sur 20, ce qui est une approximation.

## Un résultat

Pour une même copie (valeur de référence 10), on mesure l’écart‑type σ des notes obtenues, avec 500 correcteurs et 2 000 copies, en moyenne sur 32 réplications :

| Dispersion des copies | Ancre | σ moyen | Écart‑type des réplications |
|---|---|---|---|
| 0 (même copie) | non | 2,22 | 0,08 |
| 0 (même copie) | oui | 2,66 | 0,06 |
| 1 | non | 2,41 | 0,06 |
| 1 | oui | 2,85 | 0,07 |

* Avec une même copie et sans ancre, on retrouve σ ≈ 2,2, proche des 2,19 de l’article. Mais c’est vrai **par construction** (1,96 et 0,98 ont été choisis pour cela) : ce résultat valide l’implémentation, pas le modèle.
* L’ancre augmente la dispersion d’environ 0,44, ce qui va dans le sens du contraste décrit par l’article.
* Quand les copies sont différentes, leur dispersion s’ajoute à celle des correcteurs.

---

## Ce qui m’a résisté

* **Séparer sévérité et incertitude.** L’article ne donne qu’une dispersion totale ; avec une seule copie corrigée par chaque professeur, on ne peut pas distinguer les deux, d’où l’hypothèse 80 / 20.
* **Le sens du contraste.** Dans une première version, l’ancre agissait à l’envers : elle rapprochait la note de la copie précédente au lieu de l’en éloigner, ce qui *réduisait* la dispersion. Un test sur deux copies sans bruit l’a révélé.
* **« Une même copie » ou des copies différentes.** Mon histogramme mélangeait la dispersion des copies et celle des correcteurs, ce qui donnait un σ proche de 2,19 par compensation. J’ai ajouté un curseur « dispersion des copies » pour séparer les deux effets.

## À ne pas lui faire dire

Cette simulation montre qu’une note isolée est une mesure incertaine d’une performance. Elle ne montre ni qu’il faut supprimer la notation, ni qu’une autre méthode serait meilleure : l’article lui‑même ne conclut pas à un rejet absolu de la notation subjective. Elle ne reproduit pas non plus le chiffre de 44 % de verdicts modifiés rapporté dans l’article (92 sur 210), et ses intensités sont des hypothèses réglables, pas des mesures.

## Démarche

Ce projet a été repris depuis le début, avec un assistant IA (Claude) utilisé comme tuteur : il m’a posé des questions, vérifié mes calculs et signalé des erreurs. Une première version du projet avait été réalisée avec une aide beaucoup plus directe de l’assistant.

---

## Annexes

* [Rapport du projet (PDF)](bruit-notes/annexes/rapport_bruit_notes.pdf)
* [Code source du projet (ZIP)](bruit-notes/annexes/projet_bruit_notes.zip)

Pour lancer le programme, il faut Python 3 ; `tkinter` est inclus dans la plupart des installations (sous Ubuntu : `sudo apt install python3-tk`). Depuis le dossier du ZIP décompressé :

```bash
python3 main.py
```

[Retour aux projets](../projects.md)
