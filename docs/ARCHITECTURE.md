# Architecture — Portfolio Selyan

> Statut : décrit `main` au commit `3e67de7` · Revu le : 2026-11-29

## Vue d'ensemble

Site Next.js 15 (App Router, `output: standalone`), pages prérendues.
Lock : Next 15.5.15, React 19.2.5.

| Élément | Emplacement |
|---|---|
| Page d'accueil | `app/page.tsx`, sections dans `components/sections/` |
| Page CV | `app/cv/page.tsx`, PDF et aperçus dans `public/cv/` et `public/cv.pdf` |
| Contenu et JSON-LD | `lib/data.ts` |
| SEO | `app/sitemap.ts`, `app/robots.ts`, `app/opengraph-image.tsx`, `app/twitter-image.tsx`, `public/llms.txt` |
| Scène 3D | `components/PersistentScene.tsx` |
| En-têtes, réécritures, redirections | `next.config.mjs` |

## Routes

- `/` et `/cv`.
- Réécritures internes : `/cv/corporate` → `/cv.pdf`, `/cv/research` → `/cv/research.pdf`.
- Redirection 308 de `www.selyanmouhali.fr` vers l'apex, chemin conservé.

## Sécurité

- CSP statique (pas de nonce, pages prérendues) : `unsafe-inline` pour scripts et
  styles de Next ; `frame-src` limité à `FRAME_HOSTS` ; images de `cdn.simpleicons.org` ;
  `connect-src` vers `api.web3forms.com`.
- HSTS `max-age=31536000`, `X-Frame-Options: SAMEORIGIN`, `poweredByHeader: false`.
- Test : `tests/security-headers.test.mjs` (`npm run test:headers`).

## Services externes

| Service | Usage |
|---|---|
| Web3Forms | envoi du formulaire de contact (clé publique dans `lib/data.ts`) |
| Simple Icons CDN | logos de la section Stack |
| Sites tiers en iframe | aperçus live de projets (`FRAME_HOSTS`) |
| Cloudflare | DNS et proxy, politique des robots IA (hors dépôt) |

## Livraison

- `Dockerfile` en trois étapes (`npm ci`, build, runner `node server.js`, port 3000, utilisateur non root).
- Hébergé sur le VPS KS1 via Dokploy. Une fusion dans `main` est en général suivie
  d'un déploiement, sans action de Selyan. Relevé du 30/12/2026 dans les journaux
  de déploiement : 10 des 12 dernières fusions (#3 à #15) ont un journal démarré
  entre 2 secondes et 7 minutes après la fusion ; #3 et #11 n'en ont pas. Le
  réglage Dokploy lui-même n'a pas été lu, et la cause des deux absences n'est
  pas connue : vérifier le site en ligne après chaque fusion.
- Aucune CI dans le dépôt.

## Vérification

- `npm run build`, `npm run typecheck`, `npm run lint`, `npm run test:headers`.
- Pas de test de rendu automatisé.

## Décisions liées

- Aucun ADR. Voir `docs/adr/README.md`.
