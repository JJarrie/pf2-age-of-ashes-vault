---
type: index
aliases: ["Index des Créatures", "Bestiaire", "MOC Créatures"]
tags: [moc, creature]
statut: complet
---

# Index des Créatures

> Bestiaire de la campagne, **généré dynamiquement** via **Obsidian Bases** (module *core*, aucun plugin requis) à partir du frontmatter de `05-Creatures/`. Voir aussi [[Index des PNJ]] (antagonistes nommés) · [[PNJ récurrents]].
> ℹ️ Nécessite le module **Bases** activé (Paramètres → Modules core → Bases). Les blocs affichent un sélecteur de vues (Par niveau / Boss / Ébauches).

```base
filters:
  and:
    - 'type == "creature"'
properties:
  niveau:
    displayName: Niv
  traits:
    displayName: Traits
  file.name:
    displayName: Créature
views:
  - type: table
    name: Par niveau
    order:
      - file.name
      - niveau
      - traits
    sort:
      - property: niveau
        direction: DESC
  - type: table
    name: Boss (niv ≥ 15)
    filters:
      and:
        - 'niveau >= 15'
    order:
      - file.name
      - niveau
      - traits
    sort:
      - property: niveau
        direction: DESC
  - type: table
    name: Ébauches à compléter
    filters:
      and:
        - 'statut == "ébauche"'
    order:
      - file.name
      - niveau
    sort:
      - property: file.name
        direction: ASC
```

### Filtrer par livre
Duplique une vue et ajoute un filtre `file.hasTag("livre-4")` (remplace le numéro). Exemple isolé :

```base
filters:
  and:
    - 'type == "creature"'
    - 'file.hasTag("livre-6")'
views:
  - type: table
    name: Créatures du Livre 6
    order:
      - file.name
      - niveau
      - traits
    sort:
      - property: niveau
        direction: DESC
```

---

## Repli statique (hors Obsidian)
Une note par créature dans `05-Creatures/` (frontmatter `niveau` + `traits`). Les **boss** ont une note dédiée : [[Manifestation de Dahak]] (24), [[Téyam Ishtori]] (19), [[La Plainte qui érode]] (17)… Antagonistes nommés : voir [[Index des PNJ]]. Recherche Obsidian : `path:05-Creatures`.

## Liens
- [[Âge des Cendres — Tableau de bord]] · [[Vues dynamiques]] · [[Index des PNJ]]
