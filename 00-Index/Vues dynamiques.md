---
type: index
aliases: ["Vues dynamiques", "Tableau de bord Dataview", "Tableau de bord (Bases)", "Dashboard"]
tags: [moc, bases, outil]
statut: complet
---

# Vues dynamiques (Obsidian Bases)

> Vues **auto-générées** exploitant le frontmatter cohérent du vault (`type`, `livre`, `niveau`, `statut`, `tags`), via le module *core* **Bases** — **aucun plugin communautaire requis**.
> ℹ️ Activer le module : Paramètres → **Modules core** → **Bases**. Chaque bloc ```base``` propose un sélecteur de vues.

## Suivi de préparation & navigation
```base
properties:
  type:
    displayName: Type
  statut:
    displayName: Statut
  livre:
    displayName: Livre
  niveaux:
    displayName: Niveaux
  role:
    displayName: Rôle
  lieu:
    displayName: Lieu
  file.name:
    displayName: Note
views:
  - type: table
    name: Chantiers (à compléter)
    filters:
      or:
        - 'statut == "ébauche"'
        - 'statut == "en cours"'
    order:
      - file.name
      - type
      - statut
    sort:
      - property: statut
        direction: ASC
  - type: table
    name: Scénario par livre
    filters:
      and:
        - 'type == "scenario"'
    order:
      - file.name
      - livre
      - niveaux
      - statut
    sort:
      - property: livre
        direction: ASC
  - type: table
    name: PNJ du Livre 6
    filters:
      and:
        - 'type == "pnj"'
        - 'file.hasTag("livre-6")'
    order:
      - file.name
      - role
      - lieu
    sort:
      - property: file.name
        direction: ASC
```

## Astuces
- **Autre livre** : dans la vue *PNJ du Livre 6*, remplace `file.hasTag("livre-6")` par `livre-1`…`livre-5`.
- **Autre type** : change `type == "pnj"` en `"lieu"`, `"faction"`, `"objet"`…
- **Éditeur visuel** : ouvre le bloc et utilise l'icône ⚙️ pour ajouter colonnes/filtres/tris sans toucher au YAML.
- Un bloc ```base``` peut aussi être exporté en fichier `.base` autonome (ouvrable en onglet plein écran).

## Note de portabilité
Comme toute vue dynamique (Bases *ou* Dataview), ces tableaux ne s'affichent **que dans Obsidian** — en Markdown brut, seul le YAML apparaît. Le contenu « source » reste, lui, dans les notes individuelles.

## Liens
- [[Âge des Cendres — Tableau de bord]] · [[Index des Créatures]] · [[Systèmes alternatifs]]
