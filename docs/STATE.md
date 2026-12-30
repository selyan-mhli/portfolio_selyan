# État courant — Portfolio Selyan

> Dernière mise à jour : 2026-12-30 · Reprend les points ouverts de l'audit du
> 10/10/2026 et du rapport Codex du 3/11/2026 (supprimés).

<!-- stack-state:facts:start -->
## Faits vérifiés automatiquement

- Racine : `/Users/selyan/dev/wt/docs-portfolio`
- Branche : `docs/menage-2026-11-29`
- HEAD : `3e67de75e93e62da0d7e5b32a6978bb921cd66dd`
<!-- stack-state:facts:end -->

## Phase

Site en ligne, en entretien. Production vérifiée le 30/12/2026 : les 4 adresses
du plan du site, `robots.txt` et `llms.txt` répondent en 200, HSTS et CSP présents.

## Faits vérifiés dans le dépôt

- Dernier changement de code sur `main` : `725a00c` du 30/12/2026, description
  d'accueil ramenée à 158 caractères (PR #15), en ligne le même jour.
- Cette fusion a été suivie d'un déploiement Dokploy deux minutes plus tard, sans
  action de Selyan (voir `docs/ARCHITECTURE.md`, section Livraison).
- Faits de l'audit du 10/10 déjà réglés dans le code : mouvement réduit du hero,
  `llms.txt` réécrit, sitemap sans fragment, robots IA (sauf Bytespider),
  www → apex, HSTS, `x-powered-by` retiré, section Services retirée,
  `makesOffer` retiré du JSON-LD.
- `public/privasee-demo.mp4` et `public/privasee-demo.jpg` ne sont référencés
  nulle part dans `app/`, `components/` ni `lib/`.
- Aucune CI. Le 30/12/2026 : `npm run typecheck`, `npm run test:headers` (5 tests)
  et `npm run build` passent.

## Points ouverts

- JSON-LD : `nationality` reste la chaîne « Française » (schema.org attend un `Country`) ;
  pas de champ `email` ni `contactPoint` dans `Person`.
- Démonstrateur MégaWatt servi par une adresse `sslip.io` (IP visible, fragile).
- Photo du hero en `<img>` brut (`components/sections/Hero.tsx`), sans `next/image` :
  piste de gain LCP relevée par l'audit du 10/10, non mesurée.
- Pages projet dédiées : attendent du contenu de Selyan.
- `SEO_GEO_STRATEGIE.md` : carte d'identité antérieure à Aksel AI ; actions manuelles non suivies.
- Neuf branches distantes hors `main` (relevé du 30/12/2026), non triées.
- `npm run lint` ne tourne pas : aucune configuration ESLint dans le dépôt, la
  commande ouvre l'assistant de configuration de Next.js.
- Deux fusions (#3 et #11) sans journal de déploiement : cause non connue.

## Prochaine action

- À préciser par Selyan. Candidat rapide : corriger `nationality` et ajouter
  `email` au JSON-LD ; fini quand le validateur schema.org ne signale rien.
