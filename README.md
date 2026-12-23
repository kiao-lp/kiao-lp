---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Découvrir Kiao

Le [sommaire](index.html) présente [le portail client de Lormel & Veyrac](chef-de-projet.html) et quatre autres cas d’usage de Kiao. Pour modifier les exemples de **logistique, recrutement, bâtiment et recherche**, éditez la liste directement dans `index.html`. Le sommaire et le récit du portail donnent accès aux guides d’installation pour [Windows](installation/windows.html), [macOS](installation/macos.html) et [Linux](installation/linux.html). Les pages partagent [styles.css](styles.css).

Le tableau de Lormel & Veyrac apparaît en thème **Dark** dans la [vignette WebP](captures/lv-portail-client.webp) de 1 120 px de large. Le lien « Agrandir » ouvre la [capture PNG](captures/lv-portail-client.png) en thème **Pro light**. Lors d’une mise à jour, reportez les dimensions de chaque fichier dans sa balise `<img>`.

Pour prévisualiser le site, lancez `python3 -m http.server 8000` à la racine du dépôt, puis ouvrez `http://localhost:8000/`.

Pour publier le site sur GitHub Pages, choisissez la branche **`main`** et le dossier **`/ (root)`**. Le fichier `.nojekyll` permet de servir directement le HTML, le CSS et les images. Gardez les liens internes relatifs pour que le site fonctionne aussi sous `/kiao-lp/`. [Configurer la source de publication](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
