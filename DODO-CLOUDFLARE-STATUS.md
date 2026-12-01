# État Dodo sur Cloudflare — NON PRÊT POUR ENCAISSER

Cette version peut être déployée comme site statique sur Cloudflare Pages, mais les paiements ne sont pas opérationnels. Les endpoints d'origine dépendaient du runtime Vercel Node et de `firebase-admin`; ils ont été retirés du dossier déployable afin d'éviter de publier des routes cassées ou de laisser croire qu'un paiement fonctionne. Le bouton Premium est neutralisé.

## Travaux obligatoires avant lancement commercial
1. Porter la création de checkout vers une Cloudflare Pages Function/Worker avec appels HTTPS au backend Dodo depuis le serveur uniquement.
2. Vérifier Firebase ID tokens dans un environnement Workers compatible (ne jamais faire confiance à un UID envoyé librement par le navigateur).
3. Vérifier les webhooks Dodo avec la méthode/SDK officiellement supporté et le corps brut exact ; rejeter toute signature invalide.
4. Rendre le traitement idempotent et gérer les états actifs, annulés, expirés, échoués, remboursements et renouvellements.
5. Enregistrer les droits premium côté serveur uniquement, protéger Firestore, et ajouter une page de gestion/résiliation.
6. Tester chaque scénario en sandbox avant de basculer en production.
7. Vérifier directement auprès de Dodo l'éligibilité du vendeur établi en Tunisie et les modalités de versement. L'acceptation de paiements de clients tunisiens ne prouve pas l'éligibilité d'un marchand tunisien.

N'ajoutez aucune clé secrète au dépôt GitHub.
