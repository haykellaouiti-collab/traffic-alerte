# Checklist avant examen AdSense — Cloudflare Pages

## Avant publication
- Site statique prêt pour GitHub → Cloudflare Pages ; preset `None`, commande de build vide, répertoire de sortie `.`.
- Le code publicitaire existant utilise `ca-pub-3266873353292561`. Vérifiez impérativement que cet identifiant est bien le vôtre. S'il ne l'est pas, remplacez-le par votre propre code et la ligne `ads.txt` fournie par Google, ou retirez les annonces jusqu'à ce que votre compte soit configuré.
- Vérifiez et complétez les pages À propos, confidentialité, conditions et contact en fonction de l'activité réellement exploitée.
- Ajoutez une CMP certifiée Google avec intégration TCF lorsque requise pour les visiteurs de l'EEE, du Royaume-Uni et de la Suisse.
- Le sélecteur de langue traduit l'interface de l'outil ; il ne crée pas encore des pages linguistiques distinctes et indexables. Préparez des URL et contenus réellement localisés avant d'ajouter des balises `hreflang`.
- Vérifiez les licences, attributions et limites des fournisseurs de cartes et de routage.

## Après le premier déploiement
1. Relevez l'URL `https://<nom-du-projet>.pages.dev` réellement attribuée.
2. Remplacez `VOTRE-PROJET.pages.dev` dans `robots.txt` et `sitemap.xml` par cette URL exacte.
3. Vérifiez `/`, `/about.html`, `/privacy.html`, `/terms.html`, `/tools/trip-planner.html`, `/ads.txt`, `/robots.txt` et `/sitemap.xml`.
4. Ajoutez l'URL exacte dans Google Search Console et soumettez le sitemap.
5. Ajoutez le site dans AdSense, effectuez la vérification demandée et demandez l'examen.

## Important
Le code AdSense installé ne signifie pas que le compte ou le site est approuvé. Aucun hébergeur ne garantit l'approbation, le trafic ou les revenus. N'achetez pas de trafic artificiel et ne cliquez jamais sur vos propres annonces.
