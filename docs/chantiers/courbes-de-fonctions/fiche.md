# Fiche — Courbes de fonctions dans les figures

| | |
|---|---|
| **Type de cycle** | feature |
| **Statut** | livré |
| **Ouvert le** | 2027-01-02 |
| **Poids** | normal |

## Problème

Les leçons de maths de Tle D ont 37 figures, dont 20 montrent une courbe de fonction ou un repère dont les deux axes n'ont pas la même unité. L'application ne sait dessiner ni l'un ni l'autre : l'import refuse la leçon entière. Le contrôle des leçons refuse aussi, dans les exercices, les indices et les questions à plusieurs trous, que l'import accepte.

## Critères d'acceptation

1. Étant donné une figure « repère » avec des courbes en points, quand l'élève ouvre la leçon, alors chaque courbe est tracée dans le cadre.
2. Étant donné un repère à échelle libre, quand il s'affiche, alors chaque axe remplit le cadre avec sa propre unité.
3. Étant donné une courbe mal formée, trop longue, hors bornes ou écrite par une formule, quand on importe la leçon, alors elle est refusée et le point fautif est nommé ; le contrôle des leçons rend la même raison.
4. Étant donné un indice ou une question à plusieurs trous dans un exercice, quand on contrôle la leçon, alors elle est acceptée, comme à l'import.
5. Étant donné une figure existante, quand elle s'affiche, alors son dessin ne change pas, sauf un point posé sur le bord du cadre, qui n'est plus coupé.
6. Étant donné deux repères dans la même page, quand ils s'affichent, alors aucun n'est coupé par le cadre de l'autre (défaut déjà présent, trouvé au contrôle du rendu).

## Hors périmètre

- Écrire une formule dans une leçon : les points sont calculés avant l'import, dans le dépôt des contenus.
- Colorier l'aire sous une courbe, déplacer un point sur une courbe, la régler par un curseur.

## Risque

Le fichier importé vient de l'équipe. Menace : une formule lue dans ce fichier et exécutée dans le navigateur de l'élève. Parade : la courbe ne contient que des nombres, bornés en taille et en valeur, à l'import et dans le navigateur (ADR-0161). Aucun droit, aucune donnée, aucune migration.
