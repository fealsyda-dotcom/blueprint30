# BLUEPRINT30 — site + paiement Stripe

Ce projet contient :
- `index.html` — la page d'accueil (présentation + bouton de paiement)
- `formation.html` — la page protégée, affichée après paiement (vérifie le paiement côté serveur avant de montrer le contenu)
- `api/create-checkout-session.js` — crée la session de paiement Stripe
- `api/access.js` — vérifie le paiement et renvoie le contenu complet de la formation (le contenu de la formation est écrit dans ce fichier, il n'est **jamais** envoyé au visiteur tant que le paiement n'est pas confirmé)

## 1. Créer un compte Stripe (5 min)
1. Va sur https://dashboard.stripe.com/register et crée un compte.
2. Dans le Dashboard, va dans **Développeurs > Clés API**.
3. Copie la **clé secrète** (commence par `sk_test_...` en mode test, `sk_live_...` en mode réel).

## 2. Déployer sur Vercel (5 min)
1. Va sur https://vercel.com et connecte-toi (tu peux te créer un compte gratuit).
2. Crée un dépôt GitHub avec tous les fichiers de ce dossier (ou utilise `vercel` en ligne de commande directement depuis ce dossier avec `npx vercel`).
3. Dans Vercel, clique sur **Add New > Project**, importe ton dépôt.
4. Avant de déployer, va dans **Settings > Environment Variables** et ajoute :
   - `STRIPE_SECRET_KEY` = ta clé secrète Stripe
   - `PRICE_AMOUNT_CENTS` = le prix en centimes (ex. `9700` pour 97,00 €)
   - `PRODUCT_NAME` = le nom affiché sur la page de paiement (ex. `BLUEPRINT30 — La formation complète`)
5. Clique sur **Deploy**. Ton site est en ligne en ~1 minute, avec une URL du type `https://blueprint30.vercel.app`.

## 3. Tester avant de passer en réel
Avec une clé `sk_test_...`, utilise la carte de test Stripe : numéro `4242 4242 4242 4242`, n'importe quelle date future, n'importe quel CVC. Le paiement passera sans réel prélèvement.

Quand tout fonctionne : remplace `STRIPE_SECRET_KEY` par ta clé `sk_live_...` dans Vercel, puis redéploie (Vercel > Deployments > Redeploy).

## 4. Modifier le prix ou le nom affiché
- Le prix et le nom du produit se changent uniquement dans les variables d'environnement Vercel (`PRICE_AMOUNT_CENTS`, `PRODUCT_NAME`) — pas besoin de toucher au code.
- Pense à aussi mettre à jour l'affichage du prix dans `index.html` (`97 €` apparaît dans la section tarif), pour que ce que voit le visiteur corresponde à ce que Stripe va lui facturer.

## 5. Modifier le contenu de la formation
Le contenu (les 30 jours, les prompts, les bonus) est dans `api/access.js`, dans l'objet `COURSE_CONTENT`. Tu peux modifier les titres, ajouter des objectifs ou des prompts pour n'importe quel jour, sans toucher au reste du code. Ce fichier n'est jamais accessible publiquement : il n'est renvoyé au visiteur qu'après vérification du paiement.

## 6. Nom de domaine personnalisé (optionnel)
Dans Vercel : **Settings > Domains**, ajoute ton propre nom de domaine (ex. `blueprint30.com`) et suis les instructions DNS affichées.

## Sécurité — ce qui est déjà géré
- La clé secrète Stripe n'est jamais exposée côté navigateur.
- Le contenu de la formation vit uniquement sur le serveur (`api/access.js`) et n'est renvoyé qu'après vérification réelle du `payment_status` Stripe.
- Personne ne peut accéder au contenu en devinant une URL : l'identifiant de session Stripe est unique et non prévisible.
