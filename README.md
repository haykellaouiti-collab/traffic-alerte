# Trafic Alerte — édition Premium Dodo

Cette archive prépare uniquement la partie front-end et l'hébergement statique GitHub → Cloudflare Pages. Elle **n'active pas les paiements**.

## État des fonctions
- Interface internationale et outils présents dans la version AdSense.
- Éléments de connexion Firebase présents à configurer.
- Le paiement est volontairement désactivé dans cette archive : les anciens endpoints Vercel Node/Firebase Admin ne sont pas compatibles tels quels avec Cloudflare Pages/Workers et ont été exclus du dépôt déployable.
- Ne facturez aucun client avant migration du backend, validation des signatures webhook sur le corps brut, idempotence, synchronisation des abonnements, tests sandbox et validation des versements Dodo pour votre entité.

Consultez `DODO-CLOUDFLARE-STATUS.md`, `DODO-SETUP.md` et `README-DEPLOIEMENT-FR.md`.
