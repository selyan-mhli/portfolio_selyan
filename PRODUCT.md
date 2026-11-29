# Produit — Portfolio Selyan

> Statut : en ligne sur https://selyanmouhali.fr (non revérifié le 2026-11-29) · Revu le : 2026-11-29

## Rôle

Le portfolio est le **hub d'identité** de Selyan Mouhali : il prouve qui il est
(startups, projets, prix, presse, code). La vente des offres d'entreprise vit sur
akselai.fr, pas ici (section Services retirée le 11/10/2026).

## Publics

- Recruteurs : stage ingénieur de six mois à partir de septembre 2027.
- Entreprises et presse : renvoi vers Privasee et Aksel AI.
- Moteurs de recherche et moteurs de réponse IA.

## Identité canonique

Source à jour : `lib/data.ts` (JSON-LD) et `public/llms.txt`. En résumé :
fondateur de Privasee (DLP pour l'IA) et d'Aksel AI, étudiant ingénieur à l'UTT,
finaliste et Prix du public du MégaWatt'UTT Challenge (×EDF), finaliste Natran.
La même formulation doit se retrouver partout.

## Périmètre

### Inclus

- Page unique : hero, Privasee, projets, presse, stack, expérience, formation,
  certifications, passions, contact (formulaire Web3Forms).
- Page `/cv` : CV Corporate et Research ; PDF directs `/cv/corporate`, `/cv/research`, `/cv.pdf`.
- SEO et GEO : JSON-LD, `llms.txt`, sitemap, robots.

### Hors périmètre

- Offre commerciale détaillée (akselai.fr).
- Lien de privasee.fr vers le portfolio : écarté par Selyan le 12/10/2026.

## Décisions actives

- Robots IA d'entraînement autorisés, sauf Bytespider (12/10/2026, `app/robots.ts`
  et réglage Cloudflare hors dépôt).
- `www` redirigé vers l'apex, HSTS sans `includeSubDomains`.

## Parcours critiques

1. Recruteur sur mobile : nom et accroche visibles au premier écran → bouton CV → PDF.
2. Contact : formulaire envoyé, ou e-mail lisible.

## Mesures de succès

| Mesure | Valeur de départ | Cible | Source | Date de revue |
|---|---:|---:|---|---|
| Citation par les moteurs IA sur « Qui est Selyan Mouhali ? » | Non mesurée | À préciser | test manuel | À préciser |

## Questions ouvertes

- Pages projet dédiées (`/projets/<slug>`) : en attente de contenu réel de Selyan.
- Actions manuelles de notoriété (Wikidata, Crunchbase, presse) : voir
  `SEO_GEO_STRATEGIE.md`, statut non suivi.
