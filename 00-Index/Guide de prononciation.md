---
type: index
aliases: ["Prononciation", "Comment prononcer"]
tags: [moc, reference, outil]
source: "Terminologie Golarion / PF2 (indicatif)"
statut: complet
---

# Guide de prononciation

> Prononciations **indicatives** (approximation française) de tous les noms propres du vault — **générées dynamiquement** via **Obsidian Bases** (module *core*, aucun plugin requis) à partir des champs `phonetique` et `api` du frontmatter de chaque fiche. En cas de doute, la cohérence à ta table prime sur l'exactitude.
> ℹ️ Nécessite le module **Bases** activé (Paramètres → Modules core → Bases). Chaque bloc ci-dessous propose un sélecteur de vues (par type de fiche).
>
> **Convention** : `phonetique` = lecture simplifiée à voix haute (minuscules, tirets *à l'intérieur* d'un mot, espace *entre* mots distincts) ; `api` = transcription en alphabet phonétique international, entre barres obliques.

```base
filters:
  and:
    - 'phonetique != ""'
properties:
  type:
    displayName: Type
  phonetique:
    displayName: Phonétique
  api:
    displayName: API
  file.name:
    displayName: Nom
views:
  - type: table
    name: PNJ
    filters:
      and:
        - 'type == "pnj"'
    order:
      - file.name
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
  - type: table
    name: Lieux
    filters:
      and:
        - 'type == "lieu"'
    order:
      - file.name
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
  - type: table
    name: Créatures
    filters:
      and:
        - 'type == "creature"'
    order:
      - file.name
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
  - type: table
    name: Factions
    filters:
      and:
        - 'type == "faction"'
    order:
      - file.name
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
  - type: table
    name: Objets
    filters:
      and:
        - 'type == "objet"'
    order:
      - file.name
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
  - type: table
    name: Tout (toutes fiches confondues)
    order:
      - file.name
      - type
      - phonetique
      - api
    sort:
      - property: file.name
        direction: ASC
```

### Filtrer par livre
Duplique une vue et ajoute un filtre `file.hasTag("livre-4")` (remplace le numéro) pour n'afficher que les noms propres à un livre donné.

---

## Repli statique (hors Obsidian)
En Markdown brut (sans le module Bases), les tableaux ci-dessus n'affichent rien — la prononciation de chaque nom reste consultable directement dans le frontmatter de sa fiche (`phonetique:` / `api:`), ou via une recherche `path:02-PNJ`, `path:03-Lieux`, `path:05-Creatures`, `path:06-Factions` ou `path:04-Objets`. Quelques noms parmi les plus fréquents à table, à titre de repère rapide :

| Nom | Phonétique | API |
|---|---|---|
| Alséta (déesse, voir [[Anneau d'Alséta]]) | al-sé-ta | /al.se.ta/ |
| [[Katapesh]] | ka-ta-pèche | /ka.ta.pɛʃ/ |
| [[Kintargo]] | kin-tar-go | /kɛ̃.taʁ.ɡo/ |
| [[Kovlar]] | kov-lar | /kɔv.laʁ/ |
| [[Saggorak]] | sa-go-rak | /sa.ɡɔ.ʁak/ |
| [[Mengkare]] | meng-ka-ré | /mɛŋ.ka.ʁe/ |
| [[Dahak]] | da-ak | /da.ak/ |
| [[Ekujae]] | é-ku-jé | /e.ky.ʒe/ |

## Liens
- [[Index des PNJ]] · [[Index des Lieux]] · [[Index des Créatures]] · [[Index des Factions]] · [[Vues dynamiques]] · [[Âge des Cendres — Tableau de bord]]
