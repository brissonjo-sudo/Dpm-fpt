# Orchestration

## v1.1.0 : protoxyde d'azote et correctif des dépôts sauvages (2026-12-21)

Branche `feat/protoxyde-v1.1.0`. Opus relit chaque livrable avant la phase
suivante.

| Phase | Travail | Modèle | Parallélisation | Fichiers |
|---|---|---|---|---|
| 1a | Vérifications de droit restantes | session principale | avec 1b | aucun |
| 1b | Veille delta du socle depuis le 2026-11-03 | Sonnet | avec 1a | rapport hors dépôt, lecture seule |
| 2 | Correctif dépôts sauvages, résultats de la veille | Sonnet | après 1 | `references/` |
| 3 | Protoxyde d'azote | Sonnet | après 2 (mêmes fichiers) | `objets/`, `references/`, `SKILL.md` |
| 4 | Cas d'extension et outil | Sonnet | avec 3 (fichiers disjoints) | `tests/`, `scripts/eval_suite.py` |
| 5 | Version 1.1.0, validation, empaquetage | session principale | après 3 et 4 | marqueurs de version |
| 6 | Mesure partielle | Opus, 3 au plus | après 5 | `tests/runs/` |
| 7 | Commit et pull request | session principale | fin | |

Isolation : noms de fichiers disjoints entre sous-agents concurrents, pas de
worktree.

## Journal

- Phase 1a faite : arrêté du 19/07/2023 lu (NOR SPRP2313272A) ; CR L. 237-1
  découvert (liste des substances non retrouvée) ; aucune habilitation de la PM
  lue pour les délits du protoxyde.
- Phase 1b faite (Sonnet) : 82 identifiants, aucun delta ; une inexactitude sur
  CSI L. 512-5, vérifiée puis corrigée.
- Écart de modèle : rédaction des phases 2 à 4 par la session principale
  (Sonnet, modèle prévu), qui détenait les textes lus ; relecture confiée à un
  sous-agent Opus.
- Relecture Opus : aucun bloquant, 4 à corriger et 7 mineurs, tous traités
  avant mesure.
- Écart de conception : pas d'option `--cases` ; le fichier d'extension est lu
  d'office, ses cas ne sont joués que sur `--case-id`.
- Phase 6 faite : 9 répondants et 9 juges Opus, 9 RÉUSSITE sur 9. Écart : 4
  agents simultanés pendant un court intervalle (limite prévue : 3).
- Phase 7 : défaut trouvé après la mesure, la suite figée écrite en CRLF sous
  Windows perdait son empreinte après clonage. Outil corrigé (LF), run conservé
  octet pour octet (`.gitattributes`), vérifié sur un clone neuf. Contenu mesuré
  (`SKILL.md`, `references/`, `objets/`) inchangé depuis le commit `a528f68`.
- Après la pull request : un commentaire de veille relève que la condition de
  CSI L. 333-4 manquait, confirmé à la source ; ni la relecture Opus ni le juge
  du cas 30 ne l'avaient vu. Corrigé, attendu ajouté, cas 30 rejoué (Opus) :
  RÉUSSITE.

