# Site Vibe Studio

Site statique : aucun programme à installer, rien à compiler. Il suffit de déposer ces fichiers.

## Mettre les fichiers sur GitHub

1. Sur github.com, crée un nouveau dépôt, par exemple `vibe-studio-site`.
2. Clique sur « uploading an existing file ».
3. Glisse tout le **contenu** de ce dossier (pas le dossier lui-même). `index.html` doit se trouver à la racine du dépôt.
4. Clique sur « Commit changes ».

## Mettre le site en ligne avec Cloudflare Pages

1. Crée un compte sur Cloudflare, puis va dans « Workers & Pages » et crée un projet Pages.
2. Connecte ton compte GitHub et choisis le dépôt.
3. Laisse la commande de build vide et mets `/` comme dossier de sortie.
4. Déploie. Le site se met ensuite à jour à chaque modification sur GitHub.

## Où modifier quoi

Tout est dans `index.html` :

- **Prix et noms des offres** : cherche `const F=`
- **Contenu de chaque offre** : cherche `const IN=`
- **Phrase sous le prix** : cherche `WY=` (les économies y sont écrites à la main)
- **Tableau comparatif** : cherche `const TT=`
- **Lien Discord** : cherche `discord.gg/m73Wggr4dt` et remplace-le partout
- **Vidéo** : remplace `video/panel.mp4`, en gardant le même nom

## À faire avant l'ouverture

- Ajouter les mentions légales, les CGV et la politique de confidentialité.
- Pour l'aperçu du lien sur Discord : dans `index.html`, remplace `images/partage.jpg` par l'adresse complète, par exemple `https://ton-site.fr/images/partage.jpg`.
