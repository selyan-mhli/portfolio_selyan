# État courant — Portfolio Selyan

> Dernière mise à jour : 2026-11-29 · Reprend les points ouverts de l'audit du
> 10/10/2026 et du rapport Codex du 3/11/2026 (supprimés).

<!-- stack-state:facts:start -->
## Faits vérifiés automatiquement

- Racine : `/Users/selyan/dev/wt/docs-portfolio`
- Branche : `docs/menage-2026-11-29`
- HEAD : `3e67de75e93e62da0d7e5b32a6978bb921cd66dd`
<!-- stack-state:facts:end -->

## Phase

Site en ligne, en entretien. **Production non vérifiée le 29/11/2026** :
aucun appel au site ni accès au VPS pendant cette revue.

## Faits vérifiés dans le dépôt

- Dernier commit sur `main` : `3e67de7` du 3/11/2026, CV Corporate et Research (PR #13).
- Le redéploiement Dokploy est manuel : le déploiement de `3e67de7` n'est pas vérifié.
- Faits de l'audit du 10/10 déjà réglés dans le code : mouvement réduit du hero,
  `llms.txt` réécrit, sitemap sans fragment, robots IA (sauf Bytespider),
  www → apex, HSTS, `x-powered-by` retiré, section Services retirée,
  `makesOffer` retiré du JSON-LD.
- `public/privasee-demo.mp4` et `public/privasee-demo.jpg` ne sont référencés
  nulle part dans `app/`, `components/` ni `lib/`.
- Aucune CI ; tests non relancés pendant cette revue.

## Points ouverts

- JSON-LD : `nationality` reste la chaîne « Française » (schema.org attend un `Country`) ;
  pas de champ `email` ni `contactPoint` dans `Person`.
- Démonstrateur MégaWatt servi par une adresse `sslip.io` (IP visible, fragile).
- Photo du hero en `<img>` brut (`components/sections/Hero.tsx`), sans `next/image` :
  piste de gain LCP relevée par l'audit du 10/10, non mesurée.
- Pages projet dédiées : attendent du contenu de Selyan.
- `SEO_GEO_STRATEGIE.md` : carte d'identité antérieure à Aksel AI ; actions manuelles non suivies.
- Huit branches distantes hors `main`, non triées.

## Prochaine action

- À préciser par Selyan. Candidat rapide : corriger `nationality` et ajouter
  `email` au JSON-LD ; fini quand le validateur schema.org ne signale rien.
