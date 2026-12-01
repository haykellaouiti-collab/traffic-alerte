# Trafic Alerte V3 — Déploiement statique

## Import GitHub / Cloudflare Pages
1. Décompresser cette archive.
2. Envoyer le contenu du dossier `traffic-alerte-main` à la racine d’un dépôt GitHub.
3. Dans Cloudflare Pages, créer un projet depuis ce dépôt.
4. Framework preset : `None`. Build command : vide. Build output directory : `.`.
5. Après publication, noter l’URL exacte `*.pages.dev`.
6. Remplacer `ORIGIN` dans `robots.txt` et `sitemap.xml` par cette origine, sans barre finale, puis pousser la modification.
7. Tester chaque URL listée dans `ADSENSE-CHECKLIST.md`.

## Avant AdSense
Suivre intégralement `ADSENSE-CHECKLIST.md`. L’identifiant publicitaire existant doit être confirmé dans votre propre compte. La CMP doit être configurée dans AdSense/Privacy & messaging. Cette archive ne peut pas configurer votre compte Google à votre place.
