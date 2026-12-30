<!-- project-docs: schema=1 profile=site -->
# Consignes agents — Portfolio Selyan

> Profil : `site` · Revu le : 2026-11-29

## Ordre de lecture

1. `PRODUCT.md` : rôle du site, publics, identité canonique.
2. `DESIGN.md` avant toute modification visuelle.
3. `docs/ARCHITECTURE.md` : pages, en-têtes, déploiement.
4. `docs/STATE.md` : état présent et points ouverts.

Ne pas remplir une zone « à préciser » par supposition. Ne jamais inventer de
contenu biographique : tout fait vient de Selyan.

## Commandes

- `npm ci` puis `npm run dev`.
- `npm run build` (vérifier dans un répertoire isolé si un `next dev` tourne).
- `npm run typecheck`, `npm run lint`, `npm run test:headers`.

## Règles locales

- Contenu centralisé dans `lib/data.ts` (textes, projets, JSON-LD). Un fait modifié
  là doit rester cohérent avec `public/llms.txt`.
- Toute nouvelle `href` de projet encadrée en iframe doit être ajoutée à
  `FRAME_HOSTS` dans `next.config.mjs` ; `tests/security-headers.test.mjs` le vérifie.
- Polices via Fontsource, servies par le site. Jamais de CDN de polices.
- Toute animation respecte `prefers-reduced-motion` : le contenu du hero reste
  visible (voir `app/globals.css`, bloc mouvement réduit).
- Un CV remplacé impose de régénérer ses aperçus JPEG (commande dans `README.md`).
- Une fusion dans `main` met en général le site en ligne : Dokploy lance un
  déploiement dans les minutes qui suivent (détail dans `docs/ARCHITECTURE.md`).
  Donc pas de fusion sans mandat explicite, et vérifier le site en ligne après
  chaque fusion. Si rien n'est parti, la relance dans Dokploy reste à Selyan.
- Pas de CI dans ce dépôt : lancer soi-même build, typecheck et `test:headers`.

## Contrat de mise à jour

- rôle, public, identité → `PRODUCT.md` ; règle visuelle → `DESIGN.md` ;
- page, en-tête, déploiement → `docs/ARCHITECTURE.md` (+ ADR si durable) ;
- avancement ou point ouvert → `docs/STATE.md`.
