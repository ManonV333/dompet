# QQ (dépôt « dompet ») — consignes pour Claude

QQ est le suivi de dépenses de voyage (Bali) de l'utilisatrice. Deux dépôts GitHub :

- **`dompet`** (public, GitHub Pages) : ce code. Site statique, aucune étape de build.
- **`dompet-data`** (privé) : un seul fichier `data.json` = toutes les données. Le site le lit/écrit via l'API GitHub avec une clé stockée sur son téléphone ; Claude l'écrit via git.

## Alimenter les dépenses depuis la conversation

Quand elle raconte ce qu'elle a acheté (« nasi goreng 35k, gojek 20k, massage 150k + 20k de tips ») :

1. `git -C ../dompet-data pull` (toujours avant d'écrire : le site a pu écrire entre-temps).
2. `node scripts/dompet.mjs add '<JSON>'` avec un tableau d'objets :
   `{"label":"Nasi goreng","amount":"35k","cat":"food","pay":"cash","tip":"5k","date":"2026-11-18","currency":"IDR","note":""}`
   - `amount` accepte `35k`, `1,2jt`, `45.000`, ou un nombre. Devise par défaut IDR ; `"currency":"EUR"` sinon.
   - `cat` : `food` (repas, cafés, GoFood) · `groceries` (supermarché, eau) · `transport` (Grab, Gojek, scooter, essence, bateau) · `tips` · `leisure` = « Bien-être & sorties » (massage, sport, yoga, surf, bar) · `shopping` · `other` (laundry, SIM, santé, visa, frais) · `pro` (Google Ads ponctuel, outils) · `logement` (extras hors logements réservés).
   - Le « budget du jour » ne couvre que food, groceries, transport, tips. leisure, shopping, other se suivent **à la semaine**.
   - Grosse dépense rare (scooter au mois, gros achat) : `"spread":"week"` ou `"spread":"month"` pour l'étaler sur 7 ou 30 jours. Payé d'avance hors budget du mois (vol, assurance) : `"offBudget":true` (compte seulement dans la cagnotte).
   - `pay` : `cash` (« billets ») ou `card`. Si elle ne précise pas : `cash` pour warungs et petits montants, `card` sinon.
   - `date` : par défaut aujourd'hui à Bali (Asia/Makassar). « Hier » → date d'hier.
   - Pourboire inclus dans une dépense → champ `tip` ; pourboire seul → `cat: "tips"`.
3. `node scripts/dompet.mjs status` → lui répondre avec : reste aujourd'hui, budget de demain, ≈ par repas, enveloppes de la semaine si concernées, alertes. Court et simple : elle ne veut pas réfléchir.
4. `git -C ../dompet-data add data.json && git -C ../dompet-data commit -m "Dépenses du <date> (via Claude)" && git -C ../dompet-data push`.

Rentrée d'argent (vente Vinted, chômage, remboursement) : `upsert income '{"label":"Vente Vinted","amount":25,"currency":"EUR","date":"…","toMonth":false}'`. Elle s'ajoute à la cagnotte ; `toMonth: true` l'ajoute aussi au budget du mois.

Autres commandes : `upsert stays '{"name","place","checkin","checkout","total","currency","paid"}'` (checkout = jour du départ, non compté) · `upsert recurring '{"label","amount","currency","freq":"monthly","day"}'` (abonnements Claude, iCloud : comptés automatiquement chaque mois, ne pas les ressaisir comme dépenses) · `withdraw <montant> <frais>` (retrait DAB, pas une dépense) · `exchange <euros> <roupies>` (billets euros changés en roupies) · `settings '{...}'` · `list 3` · `delete expenses <id>` · `rate`.

## Règles

- Ne jamais ressaisir un logement réservé ou un abonnement comme dépense (double comptage).
- Les montants ambigus (« 50 » à Bali = 50 000 Rp) : confirmer si doute.
- Ce dépôt est **public** : aucun solde, montant personnel ni détail de sa vie ici. Ces infos restent dans `dompet-data` (privé).
- Cagnotte : quand elle donne ses soldes réels (épargne + compte + billets), recaler `settings.savings.amount` pour que « restent » = ses soldes. Le moteur déduit déjà ce qui est payé d'avance (nuits payées, achats étalés). Si on ajoute après coup une dépense passée déjà prélevée, augmenter `savings.amount` du même montant.
- `spread` accepte `"week"`, `"month"` ou un nombre de jours (ex. `5` pour répartir un relevé sans dates). Pour des roupies achetées à un change connu, passer `"rate"`.
- Le moteur de calcul est `js/engine.js`, partagé par le site et le script : toute règle de budget se change là.

## Vie à Bali / Boutique (depuis le 17/12/2026)

- Un seul argent, vu en deux moitiés. Le **budget du mois** (`defaultMonthlyBudget`) = la vie à Bali seulement, logement compris. La catégorie `pro` (Google Ads, stock, outils et abonnements de la boutique) n'y entre plus : elle se suit dans la carte « La boutique » (`boutiqueSummary` dans `js/engine.js`). « Tout ton argent » (cagnotte) compte tout.
- Google Ads : une ligne **par jour** (`label` "Google Ads", `cat` "pro", montant du jour lu dans Google Ads → Facturation → Activité de facturation). Ne jamais saisir le prélèvement groupé « Google » du relevé bancaire. Taxe France mensuelle : une ligne « Google Ads — taxe France ».
- Coûts produits : `cat` "pro", `label` commençant par « Stock » (ex. « Stock Ajedrezdemadera »).
- Ventes Shopify (arrivent sur Revolut) : `upsert income '{"label":"Vente boutique","amount":…,"currency":"EUR","date":"…","boutique":true}'`.
- Virements de soi à soi entre ses comptes : ne rien saisir.
- Paiement Gojek / GoPay : regarder l'historique Gojek (GoFood = repas, GoRide/GoCar = transport).
- Budget du jour plafonné : il ne dépasse jamais (reste du mois − parts étalées déjà engagées) ÷ jours restants. Si les enveloppes de la semaine ont débordé, le jour se serre (`day.squeezed`).
- Dépense exceptionnelle (réparation, santé) : elle reste dans le budget mais s'étale (`spread` en jours, ex. 90) pour se serrer la ceinture sans exploser un seul mois. Ajouter aussi `"imprevu":true` : elle apparaît alors dans « Déjà joué » et pas dans « Ce qui dépend de toi ». Les parts étalées venues d'un mois précédent sont aussi « déjà jouées » automatiquement. Le logement et la boutique (`pro`) ne sont jamais dans « ce qui dépend de toi ».
- Versements Shopify : Shopify → Finances → Versements (montant net après frais). Programmés/en attente : saisis à leur date prévue, ils ne comptent qu'à partir de ce jour.
