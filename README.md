---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Découvrir Kiao

Le [sommaire](index.html) présente d’abord [le portail client de Lormel & Veyrac](chef-de-projet.html), puis [le formulaire hors ligne de Sondécime](architecte-logiciel.html). Chaque cas s’ouvre sur le problème vécu par l’équipe et donne accès aux [guides d’installation](installation/). Les pages partagent [styles.css](styles.css).

Dans [captures](captures/), chaque tableau a deux formats de même nom. Le **WebP** de 1 120 px de large sert de vignette au sommaire. Le **PNG** haute définition s’ouvre depuis la page du cas. En cas de remplacement, reporter les dimensions de chaque fichier dans sa balise `<img>`.

Pour prévisualiser le site, lancez `python3 -m http.server 8000` à la racine du dépôt, puis ouvrez `http://localhost:8000/`.

Pour publier le site sur GitHub Pages, choisissez la branche **`main`** et le dossier **`/ (root)`**. Le fichier `.nojekyll` permet de servir directement le HTML, le CSS et les images. Gardez les liens internes relatifs pour que le site fonctionne aussi sous `/kiao-lp/`. [Configurer la source de publication](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
