# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Nature du dépôt

Ce n'est **pas un projet logiciel**. C'est un *vault Obsidian* servant à préparer la
campagne Pathfinder 2e **« Âge des Cendres »** (Age of Ashes). Aucune commande de build,
test ou lint ne s'applique.

- **Sources** : 7 PDF (français) à la racine — voir tableau ci-dessous.
- **Sortie** : notes Markdown en **français**, lues dans **Obsidian**.
- **Rôle de Claude** : lire le matériel source et produire des notes de préparation —
  scénario, PNJ, lieux, objets, créatures, factions, fils d'intrigue, aides de séance.

## Langue

- **Tout le contenu des notes est rédigé en français.**
- Utiliser la terminologie officielle de la traduction française de PF2
  (ex. « jet de sauvegarde », « classe d'armure », « degré de réussite »,
  « action », « réaction »). Ne pas traduire à la volée depuis l'anglais.
- Conserver les noms propres tels qu'ils apparaissent dans les PDF français.

## Sources (PDF → livre)

| Fichier PDF | Livre | Niveaux |
|---|---|---|
| `pf2_l01_guide_du_joueur_age_des_cendres_web_v0.pdf` | Guide du joueur | — |
| `pf2_cam01a_la_colline_du_chevalier_infernal_web_v0.pdf` | 1 — La Colline du Chevalier Infernal | 1–4 |
| `pf2_cam01b_la_secte_des_braises_web_v1.pdf` | 2 — La Secte des Braises | 4–7 |
| `pf2_cam01c_brulons_demain_web_v1.pdf` | 3 — Brûlons Demain | 8–10 |
| `pf2_cam01d_les_flammes_de_la_cite_hantee_web_v1.pdf` | 4 — Les Flammes de la Cité Hantée | 11–13 |
| `pf2_cam01e_contre_la_triade_ecarlate_web_v1.pdf` | 5 — Contre la Triade Écarlate | 14–17 |
| `pf2_cam01f_promesses_brisees_web_1.pdf` | 6 — Promesses Brisées | 17–20 |

## Lire le matériel source

- Lire les PDF avec l'outil **Read** et le paramètre `pages` (ex. `pages: "12-18"`).
- Les PDF sont **volumineux** (25–37 Mo). **Ne jamais** lire un livre entier :
  cibler des plages de pages précises pour la zone/le PNJ à documenter.
- Repérer d'abord la table des matières (premières pages) pour trouver la bonne plage,
  puis lire cette section.
- Toujours **citer la source** dans la note produite : `Livre 2, p. 34`.

## Structure du vault

```
00-Index/     Cartes du contenu (MOC), index général, tableau de bord de campagne
01-Scenario/  Déroulé du scénario, par livre puis par chapitre/rencontre
02-PNJ/        Personnages non-joueurs (une note par PNJ)
03-Lieux/      Lieux : régions, villes, donjons, salles notables
04-Objets/     Objets magiques, trésors, artefacts, documents remis aux joueurs
05-Creatures/  Blocs de stats de monstres / adversaires
06-Factions/   Organisations (ex. Triade Écarlate, Chevaliers infernaux…)
07-Intrigue/   Fils d'intrigue, chronologie, secrets, révélations
08-Seances/    Journal de partie, notes de préparation par séance
09-Systemes/   Sous-systèmes / règles alternatives (gestion de la citadelle,
               réputation des factions, mini-jeux d'intermède…)
10-Suivi/      Notes vivantes de suivi de campagne (équipe de PJ, relations
               avec les PNJ, influence des factions, ce que les PJ savent…),
               distinctes des notes de règles statiques de 09-Systemes/
99-Modeles/    Modèles de notes (templates) — voir ci-dessous
_Sources/      Réservé aux extraits/notes brutes tirés des PDF (facultatif)
```

Créer les notes dans le dossier correspondant à leur **type**.

## Conventions Obsidian

- **Liens** : relier généreusement avec `[[Nom de la note]]`. Un lien vers une note
  pas encore créée est normal — il matérialise un élément à documenter plus tard.
  - **Toujours cibler le *nom de fichier*** d'une note existante (pas seulement un
    `alias`). Pour afficher un autre libellé, utiliser `[[Nom de fichier|libellé]]`
    (ex. `[[Gug|Xevalorg]]`, `[[Chevaliers infernaux|Chevalier infernal]]`).
    Les liens qui ne résolvent que par alias peuvent apparaître **non résolus**
    selon la config Obsidian.
- **Frontmatter YAML** en tête de chaque note (voir modèles) : au minimum
  `type`, `tags`, `source`, `statut`.
- **Nommage des fichiers** : nom lisible en français, sans préfixe de dossier
  (ex. `Voz Lirayne.md`, `Trouée-de-la-colline.md`). Utiliser `aliases` dans le
  frontmatter pour les variantes/orthographes anglaises.
- **Spoilers / info MJ** : ces notes sont destinées au **meneur de jeu**. Marquer
  explicitement ce qui est *connu des joueurs* vs *secret* (section `## Secrets (MJ)`).
- **Statut** : champ `statut` = `ébauche` | `en cours` | `complet` pour suivre la prépa.
- **Info joueurs vs MJ** : marquer l'info secrète dans une section `## Secrets (MJ)`.
  En complément, on peut taguer `#pj-connu` une note (ou une info) déjà révélée aux
  joueurs, pour filtrer d'un coup ce qui est partageable.
- **Notes agnostiques des séances** : les notes de PNJ/Lieu/Objet/Créature/Faction
  décrivent le contenu de la campagne tel qu'écrit dans les livres — elles ne
  doivent **pas** mentionner de séances jouées ni de notes `08-Seances/` dans leur
  corps (`## Description`, `## Rôle dans la campagne`, `## Liens`, etc.), pour
  rester réutilisables indépendamment du déroulé réel de la partie. Si un fait de
  jeu concret (une rencontre effective, une coquille de transcription à noter,
  un événement propre à cette table) mérite d'être conservé, l'ajouter dans une
  section `## Historique de jeu` en toute fin de note, après un séparateur `---`.
  Ne pas compter uniquement sur les backlinks Obsidian pour ce cas : le bloc dédié
  garde un contexte lisible sans avoir à ouvrir chaque note de séance.

## Modèles

Les modèles vivent dans `99-Modeles/`. Lors de la création d'une note, partir du
modèle du type correspondant (PNJ, Lieu, Objet, Créature, Faction, Scénario, Séance,
Système) pour garder une structure homogène.

## Workflow de préparation

1. Déterminer le **type** de note et le **livre/pages** source.
2. Lire la plage de pages ciblée.
3. Créer la note à partir du modèle, en **français**, dans le bon dossier.
4. **Relier** aux notes connexes (PNJ ↔ Lieu ↔ Faction ↔ Scénario).
5. **Citer** la source (`Livre X, p. Y`) et renseigner le frontmatter.

<!-- rtk-instructions v2 -->
# RTK (Rust Token Killer) - Token-Optimized Commands

## Golden Rule

**Always prefix commands with `rtk`**. If RTK has a dedicated filter, it uses it. If not, it passes through unchanged. This means RTK is always safe to use.

**Important**: Even in command chains with `&&`, use `rtk`:
```bash
# ❌ Wrong
git add . && git commit -m "msg" && git push

# ✅ Correct
rtk git add . && rtk git commit -m "msg" && rtk git push
```

## RTK Commands by Workflow

### Build & Compile (80-90% savings)
```bash
rtk cargo build         # Cargo build output
rtk cargo check         # Cargo check output
rtk cargo clippy        # Clippy warnings grouped by file (80%)
rtk tsc                 # TypeScript errors grouped by file/code (83%)
rtk lint                # ESLint/Biome violations grouped (84%)
rtk prettier --check    # Files needing format only (70%)
rtk next build          # Next.js build with route metrics (87%)
```

### Test (60-99% savings)
```bash
rtk cargo test          # Cargo test failures only (90%)
rtk go test             # Go test failures only (90%)
rtk jest                # Jest failures only (99.5%)
rtk vitest              # Vitest failures only (99.5%)
rtk playwright test     # Playwright failures only (94%)
rtk pytest              # Python test failures only (90%)
rtk rake test           # Ruby test failures only (90%)
rtk rspec               # RSpec test failures only (60%)
rtk test <cmd>          # Generic test wrapper - failures only
```

### Git (59-80% savings)
```bash
rtk git status          # Compact status
rtk git log             # Compact log (works with all git flags)
rtk git diff            # Compact diff (80%)
rtk git show            # Compact show (80%)
rtk git add             # Ultra-compact confirmations (59%)
rtk git commit          # Ultra-compact confirmations (59%)
rtk git push            # Ultra-compact confirmations
rtk git pull            # Ultra-compact confirmations
rtk git branch          # Compact branch list
rtk git fetch           # Compact fetch
rtk git stash           # Compact stash
rtk git worktree        # Compact worktree
```

Note: Git passthrough works for ALL subcommands, even those not explicitly listed.

### GitHub (26-87% savings)
```bash
rtk gh pr view <num>    # Compact PR view (87%)
rtk gh pr checks        # Compact PR checks (79%)
rtk gh run list         # Compact workflow runs (82%)
rtk gh issue list       # Compact issue list (80%)
rtk gh api              # Compact API responses (26%)
```

### JavaScript/TypeScript Tooling (70-90% savings)
```bash
rtk pnpm list           # Compact dependency tree (70%)
rtk pnpm outdated       # Compact outdated packages (80%)
rtk pnpm install        # Compact install output (90%)
rtk npm run <script>    # Compact npm script output
rtk npx <cmd>           # Compact npx command output
rtk prisma              # Prisma without ASCII art (88%)
```

### Files & Search (60-75% savings)
```bash
rtk ls <path>           # Tree format, compact (65%)
rtk read <file>         # Code reading with filtering (60%)
rtk grep <pattern>      # Search grouped by file (75%). Format flags (-c, -l, -L, -o, -Z) run raw.
rtk find <pattern>      # Find grouped by directory (70%)
```

### Analysis & Debug (70-90% savings)
```bash
rtk err <cmd>           # Filter errors only from any command
rtk log <file>          # Deduplicated logs with counts
rtk json <file>         # JSON structure without values
rtk deps                # Dependency overview
rtk env                 # Environment variables compact
rtk summary <cmd>       # Smart summary of command output
rtk diff                # Ultra-compact diffs
```

### Infrastructure (85% savings)
```bash
rtk docker ps           # Compact container list
rtk docker images       # Compact image list
rtk docker logs <c>     # Deduplicated logs
rtk kubectl get         # Compact resource list
rtk kubectl logs        # Deduplicated pod logs
```

### Network (65-70% savings)
```bash
rtk curl <url>          # Compact HTTP responses (70%)
rtk wget <url>          # Compact download output (65%)
```

### Meta Commands
```bash
rtk gain                # View token savings statistics
rtk gain --history      # View command history with savings
rtk discover            # Analyze Claude Code sessions for missed RTK usage
rtk proxy <cmd>         # Run command without filtering (for debugging)
rtk init                # Add RTK instructions to CLAUDE.md
rtk init --global       # Add RTK to ~/.claude/CLAUDE.md
```

## Token Savings Overview

| Category | Commands | Typical Savings |
|----------|----------|-----------------|
| Tests | vitest, playwright, cargo test | 90-99% |
| Build | next, tsc, lint, prettier | 70-87% |
| Git | status, log, diff, add, commit | 59-80% |
| GitHub | gh pr, gh run, gh issue | 26-87% |
| Package Managers | pnpm, npm, npx | 70-90% |
| Files | ls, read, grep, find | 60-75% |
| Infrastructure | docker, kubectl | 85% |
| Network | curl, wget | 65-70% |

Overall average: **60-90% token reduction** on common development operations.
<!-- /rtk-instructions -->