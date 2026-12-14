---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Découvrir Kiao

Ce site reprend les présentations et les guides d’installation de `pub/docs/promo` dans le monorepo `kiao-pub`. L’accueil est dans [index.html](index.html), les guides dans [installation](installation/) et la feuille de style dans [styles.css](styles.css).

Pour prévisualiser le site, lancez `python3 -m http.server 8000` à la racine du dépôt, puis ouvrez `http://localhost:8000/`.

Pour publier le site sur GitHub Pages, choisissez la branche **`main`** et le dossier **`/ (root)`**. Le fichier `.nojekyll` permet de servir directement le HTML, le CSS et les images. Gardez les liens internes relatifs pour que le site fonctionne aussi sous `/kiao-lp/`. [Configurer la source de publication](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
