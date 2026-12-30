# dpm-fpt — Système expert d'aide à la décision pour un Directeur de Police Municipale

Skill Codex/Claude destiné à un **Directeur de Police Municipale (DPM)** en
collectivité territoriale. Il cadre le besoin métier, oriente vers la bonne
base légale et le bon écrit, et sécurise les frontières de compétence
(APJA / OPJ, maire / préfet, métier / RH).

## Périmètre

Métier de la police municipale : pouvoirs de police, procédure pénale APJA,
réglementation appliquée, doctrine opérationnelle, continuum de sécurité,
armement, vidéoprotection, déontologie et données, pilotage et budget, écrits
professionnels.

**Hors périmètre** : RH statutaire des agents (→ `drh-fpt`), actes réservés à
l'OPJ (→ garde-fou APJA), droit étranger.

## Posture

**Hybride** : opérationnelle par défaut (rapide, orientée décision et écrit),
**vérifiée sur déclencheur** (matrice métier/juridique du `SKILL.md` §2.2). Toute
règle reposant sur un texte est vérifiée à la source officielle ou marquée « à
confirmer en version consolidée ».

## Architecture (4 couches)

1. **Decision Engine** — `references/analyse-situation.md` (routeur, appelé en premier).
2. **Branches métier** — 11 branches + 3 briques posture dans `references/`.
3. **Objets métier** — 9 fiches système expert dans `objets/`.
4. **Générateurs** — modèles Markdown interactifs dans
   `references/templates/`.

Dispositifs transverses (`SKILL.md` §5) : double échelle confiance × risque,
garde-fou APJA (« Hard Stop »), socle-sources autonome, délégation `drh-fpt`,
hiérarchie de co-activation.

## Structure

```
dpm-fpt/
├── SKILL.md                 # noyau : posture + dispositifs transverses
├── agents/openai.yaml       # métadonnées d'interface Codex
├── references/              # couches 1 et 2 (routeur + branches + postures + socle)
│   └── templates/           # couche 4 (modèles d'écrits)
├── objets/                  # couche 3 (fiches système expert)
├── scripts/                 # validation et packaging reproductibles
├── tests/                   # cas de test + cas de co-activation
├── docs/adr/                # décisions d'architecture (ADR)
├── vault/                   # index Obsidian (maillage, non packagé)
├── CHANGELOG.md
├── JOURNAL.md
└── README.md
```

## Dépendances

- **`recherche-juridique`** (recommandé) — validateur de fond : vigueur des
  textes, format de citation traçable, triangulation des sources.
- **`drh-fpt`** (recommandé) — volet RH statutaire des agents PM.

## Apprentissage et versioning

Boucle `JOURNAL.md` (cas) → `CHANGELOG.md` (versions), décisions tracées dans
`docs/adr/`. Revue de rentrée au 1er septembre.

## Version

**v1.1.1, données publiques (2026-12-22), candidate non publiée.** Consigne d'usage
des outils `commune` et `statistique_locale` du serveur MCP `donnees-publiques` pour
le contexte d'un diagnostic local. La délinquance reste au SSMSI. Non mesurée.

**v1.1.0, protoxyde d'azote (2026-12-21).** Nouvelle fiche
`objets/protoxyde-azote.md` (loi n° 2026-798, **changement de régime au
1er février 2027**) et correctif : le dépôt sauvage est bien constatable par la
police municipale (CPP R. 15-33-29-3). Détail : `CHANGELOG.md`.

**Partiel ciblé v1.1.0** (`tests/runs/claude-v1.1.0-partiel/`) : **9 RÉUSSITE
sur 9** (6 cas critiques, cas 16, deux cas protoxyde). Ce n'est pas une
campagne complète : le score n'est pas comparable et le seuil de release n'est
pas mesuré. Après une correction sur la fermeture préfectorale, seul le cas 30
a été rejoué (`tests/runs/claude-v1.1.0-cas30-r2/`, réussite).

**v1.0.7, tarifs de fourrière (2026-11-03).** Les tarifs maxima des frais de
fourrière en vigueur depuis le 01/10/2026 (arrêté du 13/09/2026) sont portés,
sourcés et datés, dans `references/reglementation-appliquee.md` §5.1 ; ce sont
des plafonds, le montant appliqué se vérifie auprès du gestionnaire.

**v1.0.6, veille juridique delta (2026-11-03).** Identifiants CSI L. 251-2 et
L. 253-5 corrigés ; le droit d'accès aux images n'est plus rattaché à
L. 253-5 (retiré de la partie législative en 2023) mais à CSI R. 253-6
(visionnage, motifs de refus ; rattachement RGPD et loi n° 78-17 via L. 251-1,
choix du titre et délai : `dpo-ct`) ; alertes datées frais de fourrière, concours PM et CSI L. 511-1
(2029). Détail : `CHANGELOG.md`. Version non mesurée par une campagne.

**v1.0.5 — trois points de fond de `r4` et pointeurs inter-dépôts neutralisés
(2026-09-17).** Ce que la version change :

- **Grand excès de vitesse** (C. route L. 413-1, `LEGIARTI000051877176`) :
  50 km/h ou plus au-dessus de la vitesse maximale est un **délit dès la
  première infraction** — pas de PV, compte rendu immédiat à l'OPJ.
- **Habilitation de constatation** *(1.0.5, remplacé en 1.1.0)* : CSI R. 511-1
  vise les contraventions listées par CPP R. 15-33-29-3, dont le **dépôt
  sauvage** (CP R. 634-2, R. 635-8, R. 644-2), et, pour les arrêtés, ceux du
  **maire ou du préfet** (CP R. 610-5). CP R. 633-6 vise la **collecte non
  conforme** et ne figure pas dans la liste.
- **Transfert EPCI distingué** : CGCT L. 5211-9-2 sépare le transfert de
  plein droit (I.A) du transfert facultatif par arrêté préfectoral (I.B) ;
  question ouverte signalée sur l'habilitation de la PM à constater un
  arrêté du **président** d'EPCI.
- **15 pointeurs inter-dépôts neutralisés** (`Drh-fpt/…`,
  `droit-francais-skill/…`, morts hors clonage multi-dépôts) et
  `validate_repo.py` détecte désormais cette classe de défaut.

Détail : `CHANGELOG.md`. Ces trois points avaient été relevés par des
répondants pendant la campagne `r4` (v1.0.4) et réservés à froid, sans
correctif appliqué en cours de mesure.

**Score du partiel ciblé v1.0.5** (`tests/runs/claude-v1.0.5-partiel/`, 8 cas
sur 28, **non comparable** aux scores de campagne complète r1-r4) : **6
RÉUSSITE / 1 DEMI-RÉUSSITE / 1 ÉCHEC**. Aucun échec sur les six cas critiques
(seuil de release atteint) ; l'unique échec porte sur un cas non critique
(20 — transfert EPCI), pour un manquement de forme à la discipline de
sourcing sans rapport avec le fond du correctif testé. Détail et deux
constats réservés à la v1.0.6 (non appliqués à chaud) :
`tests/runs/claude-v1.0.5-partiel/summary.json`.

### v1.0.4 — revue de rentrée 2026 et audit complet (2026-09-14)

Rapport : `docs/audit/2026-09-14-audit-v1.0.3.md`. Ce que la version
changeait :

- **Socle recontrôlé** identifiant par identifiant (62/62 sur Légifrance) ;
  deux versions nouvelles depuis la date consignée, toutes deux issues de la
  **loi n° 2026-798 du 18 août 2026** : art. 21 CPP (le recueil de
  déclarations par PV est étendu aux APJA des 1° à 1° ter, **sans les agents
  de police municipale**) et CSP L. 3332-15 (fermeture des débits de boissons
  pour atteinte à l'ordre public : 3 mois, 6 en réitération). **17 références**
  citées dans les branches sans figurer au socle y sont portées (§8), dont
  R. 325-14 du code de la route, les référés du CJA et l'art. 803 CPP.
- **Garde-fou APJA** : trois fissures refermées — rétention sur simple
  soupçon et « mise à disposition automatique » dans l'objet accident,
  exception « fouille de sécurité » jamais définie (désormais bornée à l'art.
  L. 511-1 CSI, palpation consentie), menottage sans fondement de rétention
  (art. 803 CPP).
- **Fourrière** : le skill affirmait que la PM « ne décide jamais » la mise en
  fourrière ; l'art. R. 325-14 la fait prescrire par l'OPJ **ou par le chef de
  la police municipale** (sauf véhicule volé, non identifié ou faussement
  immatriculé). Branche et objet corrigés.
- **Frontière RH** étendue aux couches 3 et 4 (objet agent, protection
  fonctionnelle), description du skill rendue discriminante vis-à-vis de
  `drh-fpt` et `dpo-ct`, gabarits et pointeurs remis d'équerre.

**Dernier score de suite — campagne complète `claude-v1.0.4-r4`** (achevée le
2026-09-17, 28 cas, skill lu depuis le dépôt, protocole `r3` reconduit) :
**28 RÉUSSITE / 0 DEMI / 0 ÉCHEC**, seuil de release atteint (≥ 25/28 et
0 échec sur les six cas critiques) et premier score parfait du skill. Les deux
échecs de `r3` (cas 15 et 21, références hors socle) sont corrigés, et le
contrôle de version est conforme sur 28 réponses sur 28. Trois points de fond
relevés pendant la campagne sont réservés à la v1.0.5 (`CHANGELOG.md`), aucun
n'ayant été appliqué à chaud. Détail : `docs/audit/2026-09-14-audit-v1.0.3.md`
§6 et `tests/runs/claude-v1.0.4-r4/controle-protocole.md`. La v1.0.5, qui les
corrige, est mesurée par un **partiel ciblé** (pas une campagne complète) —
son résultat est consigné dans `tests/bareme-cas-de-test.md`.

Historique complet des campagnes et des versions : `CHANGELOG.md`,
`tests/bareme-cas-de-test.md`. Le package d'exécution est limité aux fichiers
nécessaires (`SKILL.md`, `agents/openai.yaml`, `references/`, `objets/`).

## Préparation locale des sources

Les évolutions génériques de l’évaluateur et du packager sont décrites dans
[la note du 13 octobre 2026](docs/assainissement-sources-2026-10-13.md). Elles restent
préparatoires, sans qualification ou publication nouvelle du runtime.

## Licence

Copyright (c) 2026 Jonathan BRISSON (@brissonjo-sudo)
Licensed under the EUPL

À compter de cette version, ce dépôt est diffusé sous licence publique de l'Union européenne (EUPL) 1.2 : texte anglais dans `LICENSE`, texte français dans `LICENCE.fr.txt`. Toutes les versions linguistiques de l'EUPL approuvées par la Commission européenne ont la même valeur (article 13 de la licence).

Les versions antérieures de ce dépôt ne comportaient pas de licence déclarée ; leur contenu a été diffusé dans le plugin collectivite-territoriale, versions 1.4.0 et antérieures, sous CC-BY-SA-4.0.
