# Trafic Alerte — déploiement GitHub → Cloudflare Pages

## Projet
Dépôt GitHub autonome. Hébergement choisi : Cloudflare Pages (plan Free), avec URL gratuite `*.pages.dev`. Ce projet n'utilise pas Vercel.

## Publication depuis GitHub
1. Créez un dépôt GitHub distinct et envoyez **le contenu de ce dossier** à la racine du dépôt (pas le dossier parent).
2. Dans Cloudflare : Workers & Pages → Create application → Pages → Connect to Git.
3. Sélectionnez le dépôt et la branche `main`. Framework preset : `None`. Build command : laissez vide. Build output directory : `.`.
4. Déployez. Cloudflare attribuera une URL `https://<nom-du-projet>.pages.dev`. La disponibilité du nom doit être vérifiée au moment de la création.
5. Remplacez `VOTRE-PROJET.pages.dev` dans `robots.txt` et `sitemap.xml` par l'URL réellement attribuée, puis poussez les modifications sur GitHub.
6. Testez la page d'accueil, les pages légales, `/ads.txt`, `/robots.txt` et `/sitemap.xml` depuis un navigateur privé.

## Limites et précautions
- Le plan gratuit Cloudflare Pages permet le déploiement de sites statiques et la connexion Git. Les limites publiées incluent 500 builds/mois, 20 000 fichiers par site et 25 MiB par fichier. Les requêtes statiques sont gratuites et illimitées ; les fonctions serveur sont soumises aux quotas Workers. Vérifiez les conditions et quotas au moment du lancement.
- Une adresse `pages.dev` n'est pas un nom de domaine personnalisé.
- Hébergement ne signifie pas approbation AdSense, trafic garanti, ni revenus garantis.
- Ne placez jamais de clés API, mots de passe ou secrets dans le dépôt GitHub.
