# Design

Monde : **carnet à souches** (carnet de tickets « Bon pour »).

## Matières et couleurs
- Fond : carton de couverture vert bouteille `#1e3d37` (→ `#142b27`), fibres en bruit SVG.
- Tickets : papier tombola rose `#ff9db5` ; dernier ticket jaune `#ffd23f`.
- Encre d'écriture `#2b1216` / `#5c2a33` ; numéroteur rouge `#a8001c` ; tampon violet `#4b2a8c`.
- Texte sur le carton : `#ffd9e2` / `#c9ddd6`.

## Typographie (auto-hébergée, `assets/fonts/`)
- Imprimé (labels, numéros, boutons, titres de section) : Big Shoulders Display, capitales, chiffres tabulaires.
- Écrit à la main (tout ce qui est personnel) : Kalam 400/700.

## Composants
- Ticket : souche verticale (numéro N° 00x) + perforation en pointillés + encoches circulaires (masque CSS). Ombre portée sur la couche `.paper`, jamais sur le texte.
- Champ « Bon pour ___ » : label imprimé + valeur manuscrite sur un trait.
- Bouton : petit ticket à encoches latérales (jaune, encre, ou rose).
- Souches : rangée de 10, poinçonnées (trou) une fois la raison lue = progression.
- Tampon : bordure + capitales violettes avec masque d'encre irrégulier.

## Mouvement
- Ticket qui se détache (translation + rotation, ease-out exponentiel).
- Moment signature : le tampon « Pardon accordé » daté s'abat sur le ticket final + confettis de trous de poinçon.
- `prefers-reduced-motion` : tout est statique.
