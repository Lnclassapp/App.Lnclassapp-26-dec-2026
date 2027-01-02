# ADR-0161 : Une courbe de figure est une liste de points, jamais une formule
<!-- index
titre: Courbes des figures en points calculés
statut: Accepté
problematique: une courbe de `coordinate_plane` est toujours une liste bornée de points déjà calculés, jamais une formule.
-->

| | |
|---|---|
| **Statut** | Accepté |
| **Date** | 2027-01-02 |
| **Chantier** | `docs/chantiers/courbes-de-fonctions` |
| **Remplacé par** | — |

- **Règle :** une courbe de `coordinate_plane` est toujours une liste bornée de points déjà calculés, jamais une formule.
- **S'applique à :** `curves` (4 au plus, de 2 à 121 points `[x, y]` entre −50 et 50) et `scale` (`equal` ou `free`).
- **Exceptions :** aucune.
- **Pourquoi :** évaluer une formule lue dans un fichier importé ferait exécuter du code au navigateur.
- **Vérifié par :** `figure_test.rb`, `parite_import_test.rb`, `figures_structure_test.rb` (ni `eval`, ni `new Function`).
- **Remplace :** — ; complète ADR-0116 §4.2.
- **Refusé :** un analyseur de formules dans l'application.
