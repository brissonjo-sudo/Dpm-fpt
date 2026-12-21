# Objet — Accidents de la circulation (v0.1.0)

> Structure conforme à `_gabarit-objet.md`. Cet objet **agrège et pointe** ; le
> fond juridique reste dans `references/`, la jurisprudence reste renvoyée à
> `recherche-juridique`. Aucune référence numérotée ou valeur datée citée de
> mémoire : tout numéro d'article ou délai est marqué « à confirmer en version
> consolidée » sauf vérification effective en session.

**Situation type** : accident de la circulation sur la voie publique — du simple
constat à la constatation d'infraction, avec ou sans appréhension de personne,
transmission aux forces de l'ordre, secours et sécurisation du site.

**[Risque / Confiance] dominant** : **Moyen / À vérifier**. Le cadre général de
l'intervention est stable (constatation, sécurisation, rapports aux autorités),
mais la frontière APJA vs OPJ dépend du déroulement des faits (délit grave,
interpellation d'un conducteur), du droit applicable au type d'accident, et de
la convention locale de coordination avec les forces de l'ordre. Aucun délai
(délai de transmission de PV au procureur, délai de consultation d'un OPJ avant
intervention sur un crime routier) ne doit être donné de mémoire.

---

## 1. Acteurs et autorités compétentes

- **Le maire** : titulaire de la **police générale** (CGCT, art. L. 2212-2 —
  ordre, sûreté, sécurité, salubrité) et de la **police du code de la route**
  (police spéciale). Il est informé sans délai de tout accident mortel ou grave
  (blessure, dommage matériel significatif) → signaler au DPM et à la mairie
  selon la procédure locale (note d'information, rapport).
- **La police municipale (PM)** : **constate** l'accident (lieux, véhicules
  impliqués, identificateurs, contexte), **sécurise le site** (signalisation,
  éloignement des tiers, coordination avec les secours), **rend compte** sans
  délai au maire et à l'OPJ territorialement compétent (Police Nationale ou
  Gendarmerie selon la juridiction). L'agent PM n'auditionne **jamais** un
  suspect et ne retient un conducteur que sur un fondement qualifié : art. 53
  + 73 CPP en cas de crime flagrant ou de délit flagrant puni
  d'emprisonnement, ou art. 78-6 CPP dans le cadre strict d'un relevé
  d'identité et selon la décision de l'OPJ.
- **Les forces de l'État (OPJ — Police Nationale, Gendarmerie)** : seules
  compétentes pour les actes de police judiciaire (audition de suspects,
  garde à vue, perquisition liée à l'accident), notamment en cas de crime
  routier (homicide involontaire, blessures involontaires aggravées) ou de
  délit caractérisé (fuite, défaut d'assurance constaté). Dès que le seuil de
  compétence est franchi, la PM **rend compte immédiatement à l'OPJ**
  (art. 21-2 CPP). Elle ne présente une personne à l'OPJ que sur un fondement
  qualifié (art. 53 + 73 ou art. 78-6 CPP, `SKILL.md` §5.2) : le
  franchissement du seuil, à lui seul, ne crée aucun pouvoir de rétention.
- **Les secours (SAMU, pompiers)** : interviennent en parallèle de la PM sur
  base juridique propre (aide à personne). La PM **coordonne** sans entraver (→
  `../references/continuum-partenariats.md`).
- **Conflit de compétence à signaler** : un accident est souvent d'abord constaté
  par la PM (être sur le terrain en priorité), puis une OPJ prend le relais
  (besoin d'enquête, crime routier). Documenter le moment du transfert et éviter
  la contradiction d'actes (deux PV du même fait).

---

## 2. Textes applicables (pointeurs)

> Le fond juridique n'est pas reproduit ici. Pointeurs vers les branches :

- **`../references/penal-procedure.md`** §4.1 à §4.5 (qualité APJA de l'agent
  PM, constatation de faits, relations avec l'OPJ, routes art. 53/73 et 78-6
  CPP) et garde-fou APJA (actes réservés à l'OPJ).
- **`../references/reglementation-appliquee.md`** §5.1 (code de la route : vitesse
  excessive, défaut d'assurance, défaut de permis, fuite, stationnement gênant
  en lien avec l'accident — qualifications distinctes du seul accident matériel).
- **`../references/continuum-partenariats.md`** (convention de coordination
  PM/OPJ, logique de transmission et d'assistance mutuelle, délais de mise à
  disposition si appréhension en flagrance).
- Codes clés mobilisables (à confirmer en version consolidée avant toute
  citation en acte) : **code de la route** (livre V titre I et II —
  responsabilité, assurances, infractions) ; **code pénal** (homicide
  involontaire art. 221-6, blessures involontaires art. 222-19 — délits routiers
  graves nécessitant saisine rapide de l'OPJ) ; **CPP** (art. 21 et 21-2 APJA, art. 73
  mise à disposition en flagrance, art. 16 compétence OPJ).
- **Réserve systématique** : aucun délai de transmission de PV au procureur,
  aucun seuil de gravité requérant assistance OPJ, aucune classification des
  blessures n'est cité de mémoire — toujours « à confirmer en version
  consolidée » avant tout acte ou écrit.

---

## 3. Procédures (étapes, délais)

### 3.1 Première intervention — sécurisation et constatation

1. **Arrivée sur site** : priorité **sécurité des personnes et du site**.
   - Placer les véhicules de la PM en signalisation adaptée (feux, cônes,
     triangles selon le contexte, à vérifier dans les règles du code de la
     route — à confirmer en version consolidée).
   - Éloigner les tiers curieux du zone de danger immédiat.
   - Coordonner avec les secours arrivant (SAMU, pompiers) : ne pas entraver,
     signaler tout acte d'interpellation ou de constatation pénale en cours.

2. **Constatation rapide des faits** :
   - **Identifier les véhicules** : immatriculation, propriétaire/utilisateur,
     type, état apparent.
   - **Identifier les conducteurs/occupants** : identité, permis (presence et
     validité), assurance véhicule, observations de comportement (fatigue,
     langage, cohérence — **jamais de test d'alcoolémie seul : réservé à l'OPJ**,
     cf. 3.3).
   - **Localisation précise de l'accident** : adresse, carrefour, lieux-dits,
     kilomètres si route.
   - **Circonstances** : heure, condition météo/routes, direction/vitesse
     apparente, manœuvres, témoins présents.
   - **Dégâts matériels et victimes** : nombre et état apparent des blessés,
     véhicules endommagés (photos selon la procédure locale), objets projetés.
   - **Éléments d'infraction potentielle** : vitesse excessive apparente (radar
     mobile si possible), défaut d'assurance (avis du tiers), défaut de permis
     déclaré, signes de fuite du site.

3. **Tracer le constat** :
   - **Schéma de l'accident** si équipement disponible, sinon description
     textuelle précise (points de choc, position finale des véhicules, débris).
   - **Photos/vidéo** selon les disponibilités et les protections de données
     requises (→ `../references/conformite-deontologie-donnees.md`).
   - **Noms et coordonnées des témoins** présents (ne pas les interroger
     formellement — réservé à l'OPJ si flagrance criminelle).

4. **Test d'alcoolémie ou dépistage de substances** :
   - **Situation simple (accident matériel mineur, pas de délit apparent)** :
     **aucun test** — la PM ne dispose pas du pouvoir. Rendre compte, laisser
     les conducteurs circuler (sauf immobilisation d'urgence si véhicule
     dangereux).
   - **Accident grave ou soupçon de délit** (fuite, vitesse extrême, signes
     d'imprégnation alcoolique) : appel immédiat de l'OPJ et qualification du
     fondement avant toute contrainte. Le soupçon seul ne suffit pas à retenir
     le conducteur (cf. 3.3 et garde-fou §6).

### 3.2 Accidents sans infraction pénale aparente (matériel seul)

1. **Recueillir les coordonnées** des conducteurs et propriétaires, assurances
   (polices, numéro sinistre si déclaration déjà effectuée).
2. **Rendre compte** au maire ou au DPM selon la procédure locale (rapport
   d'information, fiche de synthèse) : lieux, date, heure, véhicules,
   circonstances, destiné à l'information générale et au suivi statistique de
   l'accidentalité.
3. **Orienter les conducteurs** vers leurs assurances respectives pour règlement
   amiable si possible.
4. **Vérifier l'absence de délit caché** (défaut d'assurance déclaré, défaut de
   permis, refus de donner identité) → bascule vers 3.3 en cas de découverte.
5. **Désengorger le site** une fois les relevés faits, sauf rétention
   matérielle justifiée (véhicule immobilisé, débris dangereux).

### 3.3 Accident avec suspicion d'infraction (délit, crime routier)

1. **Identifier rapidement le type d'infraction possible** :
   - Délit routier **simple** : vitesse excessive, défaut d'assurance, défaut de
     permis, stationnement fautif antérieur à l'accident → l'agent PM peut
     constater et verbaliser, si le conducteur est identifié et identifiable
     (art. 21 CPP) → voir procédure 3.4.
   - Délit **grave** ou **crime routier** : fuite du lieu, homicide involontaire
     (mort de la victime), blessures involontaires graves, infractions au code
     pénal commises avant l'accident (vol du véhicule, braquage) → **compte
     rendu immédiat à l'OPJ** (art. 21-2 CPP) et garde-fou (§6). L'auteur
     n'est **appréhendé et conduit devant l'OPJ** que si les conditions
     cumulatives des art. 53 et 73 CPP sont réunies (crime flagrant, ou délit
     flagrant puni d'emprisonnement, constaté par l'agent). Une infraction
     antérieure non flagrante (vol du véhicule des jours plus tôt) ne fonde
     pas cette appréhension : constatations, compte rendu, aucune rétention
     (`SKILL.md` §5.2, point 4).

2. **Soupçon d'imprégnation alcoolique ou de stupéfiant** :
   - La PM **ne dispose jamais** du pouvoir de dépistage ou de test biologique
     (art. L. 235-1 et seq. code de la route — texte à confirmer — réservé à
     l'OPJ ou à un professionnel de santé sur réquisition de l'OPJ).
   - **Constat d'indices** : odeur d'alcool, discours incohérent, équilibre
     défaillant, refus de souffler → transmettre l'observation à l'OPJ appelé
     sur site, **sans tenter de test soi-même** et **sans retenir la
     personne** : un soupçon ne fonde aucun pouvoir de rétention (`SKILL.md`
     §5.2, point 4). Seule une infraction **flagrante punie d'emprisonnement**,
     caractérisée par des éléments objectifs constatés (ex. conduite en état
     d'ivresse manifeste, délit de CR L. 237-1 —
     `../references/reglementation-appliquee.md` §5.1), ouvre l'appréhension
     de l'art. 73 CPP.

3. **Fuite du lieu d'accident** : si l'agent PM ne peut pas identifier le
   conducteur mais dispose d'une immatriculation (témoins, caméras) :
   - **Recherche rapide de l'immatriculation** via les outils PM disponibles
     (fichier de la préfecture ou OPJ, selon convention locale — à vérifier).
   - Si conducteur identifié mais absent du site : rapport de fuite à l'OPJ
     territorialement compétent (liaison parquet assurée par l'OPJ, art. 21-2
     CPP). S'il est retrouvé, ne le retenir que si les conditions des art.
     53/73 ou 78-6 sont réunies.
   - Si conducteur non identifié : description du véhicule pour diffusion
     ultérieure, rapport d'information transmis via l'OPJ (jamais directement
     au procureur — chaîne art. 21-2 CPP).

4. **Appel à l'OPJ** : coordonnées et délai de réponse selon la convention de
   coordination locale (→ `../references/continuum-partenariats.md`). Fournir à
   l'OPJ en arrivée les observations brutes (schéma, photos, noms de témoins,
   identité des conducteurs si connue).

### 3.4 Accidents simples avec infraction routière mineure (verbalisation PM seule)

1. **Condition requise** : conducteur identifié, identifiant valide (permis ou
   carte d'identité), **pas de soupçon de crime routier** ni d'imprégnation
   grave.
2. **Qualifier l'infraction exactement** :
   - Vitesse excessive constatée par radar mobile (à confirmer en version
     consolidée : seuils et protocole de contrôle) ?
   - Défaut d'assurance véhicule attesté par refus de produire la preuve ? Numéro
     sinistre de tiers visible (première déclaration) ?
   - Défaut de permis de conduire valide (suspension, retrait, expiration) ?
   - Franchissement de feu rouge ou stop ?
   - Non-respect de priorité de passage ?
3. **Produire un PV de contravention** (→ `../references/templates/pv-contravention.md`) avec
   les éléments factuels bruts. La mention du dispositif de constatation
   (radar, observation directe, repérage au compas si localisation) renforce la
   valeur probante du PV.
4. **Transmettre** selon le circuit de l'art. 21-2 CPP : à l'OPJ
   territorialement compétent (qui assure la liaison avec le parquet ou
   l'officier du ministère public selon la nature de l'infraction) et au
   maire — jamais directement au procureur (délai à confirmer en version
   consolidée).

---

## 4. Écrits associés (pointeurs)

- **Rapport d'information** (accident matériel seul, informant le maire de la
  circonstance, lieux, véhicules et suites données, destiné à l'information
  générale et suivi de l'accidentalité) → `../references/templates/rapport-information.md`.
- **PV de contravention** (infraction routière simple constatée : vitesse,
  défaut d'assurance, défaut de permis, franchissement de feu) →
  `../references/templates/pv-contravention.md`.
- **Rapport de mise à disposition** seulement si l'accident établit un crime
  flagrant ou un délit flagrant puni d'emprisonnement (art. 53 et 73 CPP), ou
  une route 78-6 ; conduite devant l'OPJ sans délai indu →
  `../references/templates/rapport-mise-a-disposition.md`.
- **Note au maire** (accident grave ou mortel, suivi statistique, coordination
  interservices, demande d'appui OPJ ou mesures de sécurisation du carrefour) →
  `../references/templates/note-maire-modele.md`.
- **Communication OPJ** : si mise à disposition ou simple transmission de
  constatations (schéma, photos, noms de témoins) en attente d'enquête OPJ,
  documenter le transfert d'informations par un compte rendu écrit au protocole
  local de coordination (→ `../references/continuum-partenariats.md`).

---

## 5. Jurisprudence clé (pointeur)

> Le fond jurisprudentiel n'est pas reproduit ici — renvoi à
> `recherche-juridique` pour toute recherche, vérification de vigueur et
> citation traçable.

Thèmes jurisprudentiels sensibles à signaler et à faire approfondir par
`recherche-juridique` avant usage en acte contentieux ou en défense :
- **Localisation précise de l'accident** en PV de contravention ou rapport
  d'information : l'imprécision (« avenue du centre » sans numéro ou carrefour
  nommé) est cause classique d'annulation ou de faiblesse probante.
- **Étendue du pouvoir APJA en cas d'accident grave** : la ligne entre
  constatation simple de la PM et acte réservé OPJ (enquête préliminaire,
  audition formelle) est jurisprudentiellement sensible — confirmation requise
  avant toute verbalisation en parallèle avec une enquête OPJ en cours.
- **Test d'alcoolémie ou dépistage de substances** : défense régulièrement
  soulevée lors de crime routier — la preuve de l'imprégnation dépend
  strictement du respect du protocole de dépistage (OPJ, prestataire habilité),
  pas d'observation brute de la PM.
- **Fuite du lieu d'accident** : constitution possible d'une infraction
  autonome, cumul avec l'accident lui-même (double qualification) — jurisprudence
  à approfondir pour la stratégie de poursuites.
- **Cumul accidents matériel et infraction pénale** : une fermeture administrative
  route (obstruction) relève du maire en police générale ; une interdiction de
  conduite relève du procureur ou du juge — bien distinguer autorités.

---

## 6. Check-list opérationnelle

1. **Sécurité du site en priorité absolue** : signalisation, circulation,
   éloignement des tiers — avant tout acte de constatation pénale, avant appel
   aux secours si danger immédiat pour agent.
2. **Coordination secours** (SAMU, pompiers) sans entrave — signal clair si
   acte de police judiciaire en cours (appel d'un OPJ, mise à disposition).
3. **Soupçon d'infraction pénale grave détecté** (fuite, mort, imprégnation,
   crime routier) : **appel OPJ immédiat**, transfert de toute information
   (schéma, témoins, immatriculations, photos) à son arrivée, **sans attendre
   ni chercher à "finaliser"** une constatation seule PM.
4. **Identité des conducteurs et/ou propriétaires vérifiée** : permis, assurance,
   immatriculation — tracée en vue de l'écrit (impossibilité de verbaliser sans
   identifiant valide).
5. **Type d'infraction routière correctement qualifié** : ne pas assimiler
   l'accident lui-même (dommage matériel, blessure) à une infraction au code de
   la route. L'infraction est le manquement antérieur (vitesse, priorité, défaut
   d'assurance).
6. **Test d'alcoolémie ou dépistage de substances** : **jamais tenté par la PM
   seule**. Transmettre immédiatement les indices observés à l'OPJ. Ne pas
   déduire du seul soupçon un pouvoir de rétention.
7. **Fondement de la présentation qualifié** : art. 53 + 73 en cas de crime
   flagrant ou de délit flagrant puni d'emprisonnement ; art. 78-6 si le
   relevé d'identité entre dans son champ ; sinon aucune rétention. L'appel à
   l'OPJ doit être immédiat.
8. **Garde-fou APJA (carte 1 de la décision)** : **STOP** si l'accident bascule
   vers un acte réservé OPJ (enquête, audition formelle, interpellation prolongée
   au-delà du fondement qualifié). Afficher le **STOP** en premier, rendre
   compte à l'OPJ, puis appliquer le routeur art. 53/73/78-6. Préserver les
   lieux de manière proportionnée sans entrer, fouiller, saisir ou déplacer
   hors habilitation (→ `../references/penal-procedure.md` §4.5 et `SKILL.md`
   §5.2).
9. **Écrit produit correspondant à la situation** : rapport d'information si
   accident matériel seul, PV si infraction routière mineure et conducteur
   identifié, rapport de mise à disposition seulement si une route 53/73 ou
   78-6 est établie. Ne jamais dupliquer deux PV du même accident sur des
   qualifications différentes (ex. vitesse excessive ET fuite) — hiérarchiser.
10. **Information du maire assurée** en parallèle ou immédiatement après
    l'intervention, sauf urgence OPJ en cours (en ce cas, rapide compte rendu
    dès OPJ arrivée ou prise de relais).
11. **Données personnelles** (conducteurs, témoins) traitées selon le régime
    applicable (secret des enquêtes pénales, RGPD) —  voir
    `../references/conformite-deontologie-donnees.md`.
12. **Aucun délai, aucun seuil de gravité donnés de mémoire** en PV ou note au
    maire — marqué « à confirmer en version consolidée » si incertitude persiste
    après consultation des textes locaux (convention de coordination, arrêté
    municipal, procédure interne).
