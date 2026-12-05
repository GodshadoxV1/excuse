# Pardonne-moi 🙏

Un carnet d'excuses en ligne : une enveloppe à ouvrir, 10 tickets « Bon pour » à lire un par un, un tampon « Lu » sur chacun, puis une dernière question… « Tu me pardonnes ? ».

## Ouvrir le site

👉 **https://godshadoxv1.github.io/excuse/**

Il suffit d'ouvrir ce lien sur un téléphone ou un ordinateur. Rien à installer.

## Personnaliser le lien (prénoms)

Ajoute les prénoms à la fin du lien :

```
https://godshadoxv1.github.io/excuse/?prenom=Léa&de=Max
```

| Paramètre | Effet |
|-----------|-------|
| `prenom`  | Le prénom de la personne : il s'écrit sur l'enveloppe (« Pour Léa »), dans le titre et dans la question finale. Sans ce paramètre, le site affiche **Zoé**. |
| `de`      | Ton prénom : il apparaît comme signature sur le carnet et sous la question finale. Sans ce paramètre, le site signe **Cristiano**. |

Tu peux utiliser un seul des deux, ou aucun. Remplace Léa et Max par les vrais prénoms, puis envoie le lien par SMS, WhatsApp, Instagram…

## Comment ça marche

1. **L'enveloppe** : touche n'importe où pour l'ouvrir. Les 10 tickets sortent un par un, puis le carnet apparaît.
2. **Le carnet** : appuie sur « Ouvrir le carnet ». Les tickets tombent en pile.
3. **Les 10 raisons** : touche n'importe où pour prendre le premier ticket. Chaque toucher suivant le tamponne « Lu » et sort le ticket suivant.
4. **La question finale** : après le 10e ticket, touche encore une fois. Le bouton « Non » s'enfuit, le « Oui » fait tomber le tampon « Pardon accordé » et une pluie de confettis 🎉

Au clavier : `Entrée` pour avancer, `Échap` pour tamponner le ticket ouvert.

## Mettre le site en ligne (GitHub Pages)

Si le lien affiche une erreur 404 :

1. Va dans **Settings → Pages** du dépôt : https://github.com/GodshadoxV1/excuse/settings/pages
2. Dans **Source**, choisis « Deploy from a branch ».
3. Dans **Branch**, choisis `main` et le dossier `/ (root)`, puis clique sur **Save**.
4. Attends 1 à 2 minutes, puis ouvre le lien.

Après une modification, si l'ancienne version s'affiche encore, recharge la page en vidant le cache (sur téléphone : ferme l'onglet et rouvre le lien).

## Ouvrir le site sans Internet

Tout le site tient dans un seul fichier, `index.html` (polices comprises). Télécharge-le et double-clique dessus : il s'ouvre dans ton navigateur.

## Modifier les 10 raisons

Ouvre `index.html` et cherche `const reasons = [`. Chaque raison a un titre (`title`) et un texte (`text`) : remplace-les par les tiens, enregistre, puis envoie le fichier sur GitHub.
