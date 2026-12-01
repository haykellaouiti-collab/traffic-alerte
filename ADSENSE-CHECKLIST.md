# Préparation AdSense — Trafic Alerte V3

## Ce que cette archive corrige
- Correction du doctype HTML erroné dans `tools/trip-planner.html`.
- Ajout d’une page Contact accessible et de pages À propos, Conditions et Guides plus détaillées.
- Révision des libellés radar : l’application ne dispose pas d’une base de radars vérifiés ; le module est présenté comme un indicateur GPS avec seuil manuel.
- Suppression de liens de pied de page vers des projets étrangers à Trafic Alerte.
- Ajout de métadonnées de partage et amélioration des descriptions.
- Ajout des nouvelles pages au modèle de sitemap.

## Bloquants à résoudre par le propriétaire avant demande d’examen
1. **Domaine** : déployer, puis remplacer `ORIGIN` dans `robots.txt` et `sitemap.xml` par l’URL exacte. Tester les deux fichiers en ligne.
2. **Identifiant AdSense** : vérifier dans le compte AdSense que `ca-pub-3266873353292561` est bien votre identifiant éditeur. Le script de `index.html` et `ads.txt` doivent correspondre exactement à la ligne fournie par Google. Si ce n’est pas votre identifiant, remplacer les deux avec les valeurs officielles du compte.
3. **Compte et propriété** : ajouter le bon site dans le compte AdSense, effectuer la vérification demandée et demander l’examen depuis AdSense. Le code présent ne signifie pas que le site est approuvé.
4. **CMP / consentement** : configurer dans AdSense une CMP certifiée Google intégrant le TCF pour les annonces personnalisées destinées aux utilisateurs de l’EEE, du Royaume-Uni et de la Suisse. Configurer aussi les messages de confidentialité applicables aux autres régions selon les règles locales.
5. **Données personnelles** : confirmer que l’adresse e-mail de contact est active et que la politique de confidentialité décrit exactement les outils, cookies, fournisseurs, durées et transferts effectivement utilisés.
6. **Contenu** : vérifier chaque article, ajouter des informations locales sourcées et des mises à jour éditoriales réelles. Ne pas publier de pages traduites automatiquement sans relecture humaine.
7. **Liens et tests** : tester toutes les pages, liens, cartes, calculateurs et vues mobiles. Corriger toute erreur console, lien cassé ou contenu de démonstration.
8. **Trafic** : ne jamais acheter de trafic artificiel, inciter aux clics ou cliquer sur ses propres annonces.

## Critères d’examen
Google recommande un contenu unique, original et pertinent, une navigation claire et une bonne expérience utilisateur. Les pages légales seules ne suffisent pas. Aucun nombre d’articles, thème, hébergeur ou score technique ne garantit l’approbation.

## URL à contrôler après publication
- `/`
- `/about.html`
- `/contact.html`
- `/guides.html`
- `/privacy.html`
- `/terms.html`
- `/tools/trip-planner.html`
- `/ads.txt`
- `/robots.txt`
- `/sitemap.xml`
