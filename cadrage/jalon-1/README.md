# Jalon 1 : Problème, terrain et marché (`Tournio`)

## 1. Énoncé en deux phrases

**Problème :** Les TPE qui livrent et montent des meubles pour 5 à 10 magasins indépendants ont du mal à planifier leurs tournées, synchroniser les créneaux clients et tracer leurs encaissements parce que tout passe par l'oral et WhatsApp, ce qui leur coûte jusqu'à 2 livraisons par camion et par jour, des litiges casse jusqu'à 100 € par article, des saisies d'espèces faute de justificatifs et la perte de contrats.

**Solution :** Tournio est un logiciel open source qui centralise les commandes multi-magasins d'une TPE de livraison de meubles pour planifier ses tournées (montage inclus), prouver chaque livraison et sécuriser les encaissements sans espèces.

## 2. Preuves terrain

Nous avons mené **4 entretiens terrain** : 1 entretien approfondi d'1 h 11 le 29 novembre 2026 avec Ibrahim M. (chauffeur-livreur et monteur dans une TPE francilienne anonymisée de 4 camions travaillant pour 5 à 6 magasins depuis 2019), complété le 9 décembre par 3 entretiens téléphoniques de qualification auprès d'un magasin de meubles du pôle Domus (Home Center, Rosny-sous-Bois), de My Transport (déménagement et transport, Courbevoie) et de MGI Transport (déménagement et livraison/montage, Argenteuil). Nous poursuivons le terrain avec un questionnaire et de nouveaux entretiens ciblés pour J2.

L'entretien long confirme la douleur opérationnelle chez une TPE multi-magasins : le gérant trie les tournées par département sans tenir compte des trajets ni du temps de montage, ce qui fait tomber un camion de 6 à 4 livraisons par jour (pour environ 70 € de carburant et 110 € de main-d'œuvre). Les magasins promettent des horaires sans voir la tournée, entraînant 1 à 2 heures d'attente ou des reports au dimanche, tandis que tout le suivi repose sur WhatsApp et l'oral. Un risque imprévu est ressorti sur les espèces : avec le paiement à la livraison, les livreurs cumulent parfois plus de 3 000 € dans le camion. Ce cumul est légal en soi en France, mais le paiement en espèces est plafonné à 1 000 € par transaction (art. L. 112-6 du CMF, jusqu'à 5 % d'amende, vite dépassé sur un canapé) et, sans factures vérifiables sur place, un contrôle peut mener à une saisie conservatoire pour présomption de blanchiment (art. 324-1-1 du Code pénal) ; un collègue d'Ibrahim a eu plus de 3 000 € bloqués ainsi.

Les 4 entretiens contredisent aussi deux hypothèses de départ et resserrent nettement notre cible. D'abord, le frein chez les TPE n'est pas uniquement le prix d'un logiciel : un gérant habitué à l'informel peut craindre la traçabilité fiscale et sociale, alors que les magasins partenaires subissent les annulations (~1 800 €) et les mauvais avis. Ensuite, les 3 appels du 9 décembre montrent que le problème ne touche pas toute la livraison de meubles : un magasin déjà adossé à un gros logisticien (Home Center, 8 ans sans souci), un déménageur équipé d'un chef d'exploitation et de logiciels (My Transport, dont la douleur n°1 est la main-d'œuvre) et un sous-traitant qui reçoit des tournées déjà calculées par une grande enseigne (MGI Transport pour Darty) sont **hors cible**. Le besoin se concentre sur les TPE travaillant en direct pour plusieurs petits magasins indépendants ou e-commerçants sans outil logistique.

Liens vers les preuves :
- [Compte rendu de l'entretien n°1 (29/11/2026)](../../docs/compte-rendu-entretien-livraison.md) (diffusion soumise à accord)
- [Suivi de prospection et synthèses des appels du 09/12](../../prospection/v1/prospects-tournio-idf.csv) ([méthode v1](../../prospection/v1/README.md), [guide v2](../../prospection/v2/guide-entretien-terrain.md))
- [Étude de marché et analyse produit (IPEA / INSEE / benchmark)](../../docs/etude-marche-et-produit.md)

## 3. Carte des parties prenantes

```mermaid
flowchart TB
    subgraph PAY["Prescripteurs / Payeurs potentiels"]
        MAG["Magasins de meubles indépendants (5-6 / TPE)<br/>Douleur : annulations (~1 800 €), retours (~100 €/art.), avis clients"]
    end

    subgraph DEC["Décideur / Payeur opérationnel"]
        GER["Gérant TPE livraison (4 camions)<br/>Douleur : planning manuel, erreurs de comptes, perte de contrats"]
    end

    subgraph SUB["Subissent le problème au quotidien"]
        LIV["Chauffeurs-livreurs / Monteurs<br/>Douleur : 4 livr./j vs 6, attente 1-2h, cash > 3 000 € sans justificatifs"]
        CLI["Clients finaux (B2C en ligne et magasin)<br/>Douleur : retards, créneaux ratés, litiges montage et étages"]
    end

    subgraph INF["Influenceurs / Régulateurs"]
        REG["État / Police / ZFE Grand Paris<br/>Plafond 1 000 €/achat, saisies sans justificatifs, Crit'Air 3, e-facture"]
    end

    CLI == "[€] Paiement commande" ==> MAG
    CLI -. "[€] Cash à la livraison + 10 €/étage" .-> LIV
    MAG == "[€] Prestations (50 € livr. / 100 € montage)" ==> GER
    GER == "[€] Paie (~110 €/j) moins retenues casse" ==> LIV
    LIV == "[€] Remise cash + photos WhatsApp" ==> GER

    MAG -- "Commandes WhatsApp/tél. (horaires désynchro)" --> GER
    GER -- "Planning par département" --> LIV
    LIV -- "Livraison + montage" --> CLI
    LIV -. "Photos POD (WhatsApp)" .-> MAG
    REG -. "Contrôles, amendes ZFE, saisies" .-> GER
    REG -. "Contrôles routiers, saisies cash" .-> LIV
```

## 4. Paysage concurrentiel

### Matrice de positionnement

Nous avons retenu deux axes qui reflètent les blocages vus sur le terrain :
- **Axe X (adaptation aux encombrants multi-magasins) :** un logiciel de colis classique échoue ici car il faut gérer le temps de montage variable, l'import WhatsApp/PDF sans API, les frais d'étages et la réconciliation cash/magasins/paie.
- **Axe Y (accessibilité TPE et open source) :** une TPE de 4 camions ne peut financer ni déployer un outil Enterprise facturé plusieurs milliers d'euros par mois ; le coût réduit et l'auto-hébergement conditionnent l'adoption.

```mermaid
quadrantChart
    title Positionnement (livraison de meubles TPE/PME)
    x-axis "Générique (colis / routage)" --> "Meubles, montage et multi-magasins"
    y-axis "Cher / Fermé" --> "Accessible TPE / Open Source"
    quadrant-1 "Cible Tournio"
    quadrant-2 "Accessibles mais génériques"
    quadrant-3 "TMS PME colis"
    quadrant-4 "Enterprise hors budget"
    "Statu quo (WhatsApp + Waze)": [0.22, 0.88]
    "Ma Petite Tournee (0 EUR)": [0.18, 0.78]
    "VROOM + OSRM (BSD-2)": [0.15, 0.65]
    "Fleetbase (AGPL-3.0)": [0.38, 0.58]
    "AntsRoute / Track-POD": [0.45, 0.35]
    "Urbantz / DispatchTrack": [0.85, 0.15]
    "Tournio (Cible)": [0.85, 0.85]
```

### Tableau comparatif (6 alternatives)

| Alternative | Modèle / Licence | Coût | Points forts | Limites sur le terrain |
| :--- | :--- | :--- | :--- | :--- |
| Statu quo (WhatsApp, Waze, Excel) | Informel | 0 € | Déjà utilisé partout. | Pas de suivi, erreurs de comptes, risque cash. |
| Ma Petite Tournée | Freemium FR | 0 € (base) | Simple, en français, routage rapide. | Pas d'ePOD complet, pas de montage/étages ni comptes magasins. |
| AntsRoute / Track-POD | SaaS PME | 34 à 74 €/véh./mois | Bon routage, créneaux SMS, ePOD photo/signature. | Pensé pour le colis ; pas d'import WhatsApp ni paie/casse. |
| Urbantz / DispatchTrack | SaaS Enterprise | Plusieurs k€/mois | Livraison à 2, temps de montage, reprise emballages. | Hors budget et trop lourd pour 4 camions. |
| Fleetbase (`fleetbase/fleetbase`) | Open source (AGPL-3.0) | Auto-hébergé | Plateforme complète (dispatch, tracking, app, ePOD). | Stack PHP/Ember lourde orientée API ; pas de métier meubles. |
| VROOM + OSRM (`VROOM-Project`) | Open source (BSD-2) | Gratuit | Moteur VRP/VRPTW en C++, rapide et permissif. | Moteur de calcul seul, sans interface ni app livreur. |

### Créer un nouveau projet ou contribuer à un projet existant ?

Nous créons un nouveau projet open source (`Tournio`) en nous appuyant sur VROOM + OSRM (BSD-2-Clause) pour le calcul d'itinéraires. Contribuer à Fleetbase (AGPL-3.0) n'est pas pertinent : c'est une plateforme généraliste pensée pour des équipes techniques et des intégrations API, inadaptée à une TPE de 4 camions qui travaille avec des petits magasins sur WhatsApp. Tournio vise la couche métier absente du marché : un outil léger dédié à la livraison et au montage de meubles en multi-magasins.

## 5. Déclaration d'usage de l'IA

L'IA a été utilisée sur ce jalon avec `whisper.cpp` (`large-v3-turbo`) pour transcrire en local les enregistrements audio des entretiens, et avec un assistant LLM (Claude / Gemini) pour synthétiser les entretiens, vérifier des données sourcées (IPEA, INSEE, tarifs concurrents, licences), mettre en forme les diagrammes Mermaid et relire ce document. Les décisions produit, l'analyse juridique et la validation terrain restent portées par le groupe.

## 6. Contribution et regard critique

- [Kastner Ivane — Contribution et regard critique](./kastner-ivane-contribution-critique.md)
- [Badirou Imane — Contribution et regard critique](./badirou-imane-contribution-critique.md)
- [Sow Yaya — Contribution et regard critique](./sow-yaya-contribution-critique.md)
- [Akinocho Waris — Contribution et regard critique](./akinocho-waris-contribution-critique.md)
