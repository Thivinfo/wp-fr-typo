# Changelog

Toutes les modifications notables de **wp-fr-typo** sont documentées ici.

Le format s’inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).

---

## [Unreleased]

-

## [2026-12-07] — Glossaire 609 termes (02/11/2026)

### Added
- `Fixed` → Corrigé (verb) — Readme.
- `Modified` → Modifié (verb) — Readme.
- `RSVP` → réservation (noun) — Attention au contexte. À adapter si besoin.
- `readable` → accessible en lecture (adjective) — dans le contexte des droits accordés sur les fichiers et dossiers.
- `writable` → accessible en écriture (adjective) — dans le contexte des droits accordés sur les fichiers et dossiers.

### Changed
- Restauration du glossaire officiel WordPress FR : **609 termes**, export du **02/11/2026** (après un retour accidentel à 604 termes / 19/08/2026).
- `An error occurred` : `Une erreur s‘est produite` (U+2018) → `Une erreur s’est produite` (U+2019).
- `Custom Header Image` : `Image d’en-tête personnalisée` → `Image d’entête personnalisée`.

## [2026-11-03] — Glossaire 609 termes (02/11/2026)

### Added
- `readable` → accessible en lecture (adjective) — dans le contexte des droits accordés sur les fichiers et dossiers.
- `writable` → accessible en écriture (adjective) — dans le contexte des droits accordés sur les fichiers et dossiers.

### Changed
- Synchronisation du glossaire officiel WordPress FR : **609 termes**, export du **02/11/2026**.

## [2026-09-12] — Glossaire 607 termes (11/09/2026)

### Changed
- Synchronisation du glossaire officiel WordPress FR : **607 termes**, export du **11/09/2026**.

## [2026-09-08] — Glossaire 607 termes (07/09/2026)

### Changed
- Synchronisation du glossaire officiel WordPress FR : **607 termes**, export du **07/09/2026**.

## [2026-08-28] — Consignes de traduction & automation

### Added
- Précision README : Cursor Automation met à jour le glossaire chaque jour à 11 h si le glossaire officiel a changé.
- Lien CSV vers l’export officiel du glossaire WordPress FR.

### Changed
- Renforcement des consignes dans `SKILL.md` :
  - ne jamais traduire ni modifier les noms de thèmes, d’extensions, les URLs et les chemins de fichiers ;
  - toujours prioriser les entrées du glossaire ;
  - ne pas traduire le nom de l’extension.

## [2026-08-21] — Amélioration des règles du skill

### Changed
- Enrichissement des règles et consignes dans `SKILL.md`.

## [2026-08-20] — Glossaire 604 termes & workflow

### Added
- Étape « pull le repo » en début de processus de traduction pour rester à jour.
- Lien CSV du glossaire dans la documentation.

### Changed
- Synchronisation du glossaire officiel WordPress FR : **604 termes**.

## [2026-08-14] — Automation du glossaire

### Added
- Automatisation Cursor de la mise à jour du glossaire officiel.
- Note README sur l’automation Cursor.

### Changed
- Synchronisation initiale automatisée du glossaire : **603 termes**.
- Mise à jour des consignes sur l’utilisation de la barre oblique.

## [2026-04-01] — Mémoire projet & rédaction épicène

### Added
- Hiérarchie de la rédaction épicène (neutre > combiné > point médian).
- Mémoire d’apprentissage déplacée dans le projet local (`.claude/wp-fr-typo/memory/`).
- Intégration documentée du glossaire WordPress officiel.
- Instructions de mise à jour du skill.
- Section contributeurs.

### Fixed
- Correction de l’affichage de la sidebar.

## [2026-03-31] — Première version

### Added
- Skill initial **wp-fr-typo** : traduction EN → FR conforme Polyglots WordPress.
- Règles typographiques françaises (apostrophes courbes, espaces insécables, guillemets « », etc.).
- Bannière, captures du workflow et README.
- Licence **GPL v2+**.

### Fixed
- Typographie de `SKILL.md` (apostrophes courbes + espaces insécables).
- Problèmes d’accents.
