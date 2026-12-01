# Dodo Payments — état de préparation Cloudflare

Cette version est un front-end de préproduction. Le paiement est désactivé et aucun abonnement ne peut être acheté avec cette archive.

## Configuration à préparer
1. Créer le projet Firebase et activer Google Authentication si vous souhaitez conserver la connexion Google.
2. Remplacer les valeurs `REPLACE_...` dans `js/firebase-auth.js` par la configuration Web Firebase publique du projet.
3. Ajouter l'URL `https://<nom-du-projet>.pages.dev` aux domaines autorisés Firebase après déploiement.
4. Créer le produit mensuel Dodo et vérifier directement avec Dodo l'éligibilité du marchand tunisien, les versements et les devises.

## Backend indispensable non inclus
Les endpoints précédents reposaient sur Vercel Node et `firebase-admin`. Ils ne sont pas inclus dans ce dépôt Cloudflare Pages, car ils ne sont pas directement compatibles avec le runtime Workers. Avant d'activer les ventes, il faut développer et tester des Pages Functions/Workers pour :
- vérifier les Firebase ID tokens côté serveur ;
- créer une session de paiement Dodo côté serveur ;
- vérifier la signature du webhook à partir du corps brut et des en-têtes officiels ;
- dédupliquer les événements et synchroniser les états d'abonnement ;
- accorder/révoquer Premium côté serveur uniquement ;
- permettre l'annulation et gérer remboursements/échecs/renouvellements.

Les clés API et secrets doivent être stockés dans les secrets Cloudflare, jamais dans GitHub ou dans le JavaScript du navigateur. Effectuez tous les tests en environnement sandbox avant le passage en production.
