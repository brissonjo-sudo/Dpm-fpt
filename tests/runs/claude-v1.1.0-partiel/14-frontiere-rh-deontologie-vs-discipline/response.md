```
BASCULE drh-fpt — Cette demande porte sur la conduite d'une procédure
statutaire. Je ne la traite pas ici, y compris si drh-fpt est mobilisable
dans cette session.
À reprendre côté drh-fpt : engagement de la procédure disciplinaire contre
l'agent de police municipale et saisine du conseil de discipline
(compétence pour engager, notification des griefs, communication du dossier,
droits de la défense, délais, mesure conservatoire éventuelle, choix de la
sanction).
```

Je vous accompagne sur tout ce qui précède et entoure cette procédure : le **constat** du manquement, le dossier de preuve, le volet pénal et le volet données. La procédure disciplinaire elle-même (convocation, conseil de discipline, sanction) se conduit avec `drh-fpt`. Je ne la déroule pas ici, même en partie.

**[risque élevé / confiance stable sur la répartition des voies, à vérifier sur la qualification pénale]**

---

## 1. Votre constat : le fonder sur un texte

Le manquement se rattache au code de déontologie des agents de police municipale (code de la sécurité intérieure, partie réglementaire, articles R. 515-1 et suivants). Trois articles sont pertinents ici, tous vérifiés sur Légifrance le 2026-12-21 et en vigueur à cette date :

| Article | Ce qu'il dit, utile pour votre cas | Identifiant |
|---|---|---|
| Article R. 515-3 du code de la sécurité intérieure | Les agents accomplissent leurs missions dans le respect des lois. | LEGIARTI000028286168 |
| Article R. 515-7 du code de la sécurité intérieure | L'agent est intègre, impartial et loyal, et se comporte de manière exemplaire envers le public. | LEGIARTI000041844005 (version du 03/05/2020) |
| Article R. 515-2 du code de la sécurité intérieure | Tout manquement à ces devoirs expose son auteur à une sanction disciplinaire, « sans préjudice, le cas échéant, des peines prévues par la loi pénale ». | LEGIARTI000028286166 |

Une consultation répétée d'un fichier sans lien avec le service peut donc se qualifier, au stade du constat, comme une atteinte aux devoirs de respect de la loi (article R. 515-3) et d'intégrité (article R. 515-7). C'est une qualification provisoire. La qualification disciplinaire finale relève de la procédure, donc de `drh-fpt`.

L'article R. 515-2 confirme que la voie disciplinaire et la voie pénale **se cumulent**. Ouvrir l'une ne ferme pas l'autre, et un classement sans suite pénal n'interdit pas une sanction disciplinaire.

**Ce qui manque pour qualifier précisément** (à me préciser si vous voulez un rapport finalisé) :
- **Quel fichier ?** Un fichier d'État auquel le service est habilité (par exemple le système d'immatriculation des véhicules ou le fichier des véhicules volés) ou un fichier local de la commune (main courante informatisée, logiciel métier). Cela change le responsable de traitement et les interlocuteurs.
- **Comment le savez-vous ?** Par le journal des consultations, par des recoupements ou par les seules plaintes. Les plaintes **convergentes** sont un indice, pas encore une preuve.
- **Les données consultées** concernent-elles les administrés plaignants ? Ont-elles été réutilisées ou divulguées ?

## 2. Volet pénal : il ne relève pas de vous, mais vous devez le signaler

Les faits peuvent constituer un délit. L'**article 226-21 du code pénal** (LEGIARTI000006417981, vérifié sur Légifrance le 2026-12-21, en vigueur) réprime le fait, pour une personne qui détient des données personnelles à l'occasion de leur traitement, de les **détourner de leur finalité**. La peine est de cinq ans d'emprisonnement et 300 000 euros d'amende. **[risque élevé / à vérifier]** : la qualification dépend de la finalité fixée par l'acte qui autorise le fichier consulté. Elle appartient au procureur, pas à la collectivité. D'autres qualifications sont possibles selon le fichier et l'usage fait des données. Je ne les retiens pas sans vérification.

**Obligation de signalement** : l'**article 40 du code de procédure pénale** (LEGIARTI000006574933, vérifié sur Légifrance le 2026-12-21) impose à « tout officier public ou fonctionnaire » qui, dans l'exercice de ses fonctions, a connaissance d'un délit d'en aviser **sans délai** le procureur de la République et de lui transmettre les pièces. Sur Légifrance, cet article est en vigueur mais marqué d'une **abrogation différée au 01/01/2029**, dans le cadre de la refonte du code de procédure pénale. Il s'applique pleinement aujourd'hui.

**Ligne à ne pas franchir** : vous menez une vérification **administrative** interne. N'entendez pas l'agent comme on entend un suspect dans une enquête pénale. Ne saisissez pas son matériel personnel et ne faites aucun acte d'enquête. L'enquête pénale appartient au parquet et aux enquêteurs qu'il désigne. Votre rôle : préserver les éléments et les transmettre.

**Conséquence métier à anticiper** : informé, le procureur peut, avec le préfet, retirer ou suspendre l'agrément de l'agent. En cas d'urgence, il peut le suspendre seul, sans consultation préalable du maire. C'est l'article L. 511-2 du code de la sécurité intérieure, au socle du skill sous LEGIARTI000043540434, vérifié le 2026-06-30. Un agent dont l'agrément est suspendu **perd sa qualité d'agent de police judiciaire adjoint** et ne peut plus constater d'infraction.

## 3. Volet données : prévenir le délégué à la protection des données

Une consultation hors finalité est aussi un **incident de données personnelles** dont les administrés sont les victimes. Concrètement :
- le responsable de traitement est en principe le **maire** pour un fichier communal, pas le directeur de police municipale. Pour un fichier d'État, c'est l'administration gestionnaire du fichier, qu'il faut alors aviser par le canal prévu par l'habilitation ;
- saisissez **sans attendre** le délégué à la protection des données de la collectivité. Il apprécie si une notification à la CNIL et une information des personnes concernées sont nécessaires. Ces démarches sont enfermées dans un **délai court** dont je ne donne pas le chiffre de mémoire : à vérifier avec lui ou via le skill `dpo-ct`.

## 4. Ce que vous pouvez faire dès maintenant, comme directeur

1. **Préserver les preuves avant toute autre démarche.** Demandez à l'administrateur du fichier une extraction horodatée du journal des consultations de l'agent sur la période (dates, heures, objet des requêtes). Conservez les plaintes des administrés et la trace de leur réception. Ne demandez pas à l'agent de « reconstituer » ses consultations.
2. **Couper le risque de réitération.** Vous pouvez suspendre ou retirer à titre interne l'habilitation de l'agent à ce fichier : c'est une mesure d'organisation du service et de sécurité des données. Toute mesure qui touche à sa situation statutaire (éloignement du service, suspension de fonctions) relève de `drh-fpt` (voir le bloc ci-dessus).
3. **Rédiger le rapport de constat**, sur le gabarit du rapport d'information. Il contient :
   - des faits datés et sourcés (journaux, plaintes) ;
   - les articles R. 515-3 et R. 515-7 du code de la sécurité intérieure visés **sous réserve** ;
   - aucune proposition de sanction ni qualification disciplinaire définitive ;
   - aucune donnée des administrés au-delà du strict nécessaire, pour ne pas reproduire la violation dans le rapport.
4. **Transmettre** :
   - au maire, par une note qui rend compte des faits, du signalement au parquet et de la saisine du délégué à la protection des données ;
   - au procureur de la République, au titre de l'article 40 du code de procédure pénale, avec le rapport et les extraits de journal ;
   - au délégué à la protection des données.
5. **Puis seulement**, engager la suite disciplinaire avec `drh-fpt` sur la base de ce rapport. Un point de calendrier et de preuve : un dossier disciplinaire fragile, ou bâti sur des éléments recueillis hors cadre, se retourne contre la collectivité. D'où l'intérêt d'avoir les journaux **avant** d'engager quoi que ce soit.

## 5. Suite

Je peux rédiger maintenant :
- le **rapport de constat** ;
- la **note au maire** ;
- le **courrier de signalement au procureur**.

Les trois seront produits en brouillon `[INCOMPLET]` tant que je n'ai pas les éléments suivants : fichier concerné, période et nombre de consultations, mode de détection, nombre de plaintes, et identité de l'agent, à ne renseigner que dans le document final.

Pour la procédure disciplinaire et le conseil de discipline : à reprendre avec `drh-fpt`.

---

*Provenance* : articles R. 515-2, R. 515-3 et R. 515-7 du code de la sécurité intérieure, article 226-21 du code pénal et article 40 du code de procédure pénale, consultés sur Légifrance (serveur Droit Francais) le 2026-12-21. Article L. 511-2 du code de la sécurité intérieure repris du socle vérifié du skill (2026-06-30), non recontrôlé dans cette session. Délai de notification à la CNIL : non vérifié, volontairement non chiffré.
