# EasyBar

Une petite application web pour prendre la commande de boissons d'un grand groupe.

## Utilisation

Ouvrir `index.html` dans un navigateur. Il n'y a rien à installer.

- Toucher un verre pour en ajouter un.
- Bouton moins : retirer un verre.
- Bouton reset : remettre ce verre à 0. « Tout à 0 » vide toute la commande, avec possibilité d'annuler.
- Toucher le nom d'un verre pour changer son type (vin, bière, long drink), sa couleur ou son nom, ou pour le supprimer.
- « Voir la commande » affiche la liste à lire au serveur ou à copier.

## Fonctionnement

Tout le code est dans `index.html` (HTML, CSS et JavaScript, sans dépendance). Le logo est dans `logo.png`, les icônes de l'écran d'accueil dans `icon-*.png` et `manifest.webmanifest`. La police Outfit vient de Google Fonts ; sans connexion, une police du téléphone la remplace.

Les verres et les chiffres sont enregistrés dans le navigateur (`localStorage`), sur un seul téléphone.

## Idée pour la suite

- Commande commune : chacun ajoute sa boisson depuis son propre téléphone.
