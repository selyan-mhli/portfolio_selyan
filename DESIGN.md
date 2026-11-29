# Direction design — Portfolio Selyan

> Statut : établie (refonte Hallmark du 2026-09-08, `.hallmark/log.json`) · Revu le : 2026-11-29
> Stack : Next.js 15, Tailwind CSS 3, variables CSS

## Intention

- Ton technique et assumé. Fond quasi noir, un seul accent ambre.
- Macrostructure « Long Document » : une page longue au rythme travaillé.
- Pas de section numérotée : trois voix d'ouverture de section
  (`.sec-label` mono ambre, `.sec-rule` filet de 40 px, voix terminal).

## Anti-références

- Surtitres numérotés `01 / … 10 /` (retirés).
- Grilles de cartes égales à icônes (Services et Passions retirées en ce sens).
- Fausses barres de navigateur autour des aperçus.

## Tokens

Source unique : `:root` de `app/globals.css`, repris par `tailwind.config.ts`.

| Token | Valeur | Rôle |
|---|---|---|
| `--ink` | `#0a0a0b` | fond de page |
| `--surface` | `#141418` | surfaces |
| `--line` | blanc à 8 % | filets |
| `--sand` | `#ecebe6` | texte principal |
| `--muted` | `#8b8b93` | texte secondaire |
| `--accent` / `--accent-rgb` | `#f7a233` / `247 162 51` | ambre : focus, labels, boutons |
| `--accent-ink` | `#0a0a0b` | texte sur accent |

Changer l'accent : modifier les deux lignes `--accent` et `--accent-rgb`
(valeurs RGB séparées par des espaces). `tailwind.config.ts` code aussi
`ink`, `surface`, `sand`, `muted` en dur : les garder alignés.

## Typographies

Paquets Fontsource variables, importés dans `app/layout.tsx`, servis par le site.

| Variable | Police | Usage |
|---|---|---|
| `--font-display` | Bricolage Grotesque | titres (`.serif-display` y renvoie) |
| `--font-sans` | Inter | texte |
| `--font-mono` | JetBrains Mono | labels techniques (`.mono-label`, `.sec-label`, 11 px) |

## Motion

- Lenis (défilement doux), GSAP + ScrollTrigger, framer-motion, scène three.js
  (React Three Fiber), curseur suiveur.
- Mouvement réduit : animations ramenées à 1 ms, transitions limitées aux couleurs
  (une durée globale casserait les `.from()` GSAP), curseur masqué.
  Le hero saute sa timeline en mouvement réduit.

## Accessibilité

- Focus clavier : anneau ambre 2 px sur tout le site, jamais animé.
- Contraste du texte secondaire relevé au-dessus de 4,5:1 (commit `e5c35b9`).
- Menu fermé hors de l'ordre de tabulation.

## Critères de revue visuelle

- À 375 px : nom et accroche visibles au premier écran, pas de défilement horizontal.
- Contenu complet en mouvement réduit.
- Aucune nouvelle couleur d'accent ; aucun texte secondaire sous 4,5:1.
