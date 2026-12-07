# Jalon 1 — Problème, terrain et marché (`Tournio`)

> **Statut :** Brouillon pour le point d'étape du mercredi 9 décembre 2026 — rendu final le vendredi 11 décembre 2026 (tag `jalon-1`).

---

## 1. Énoncé en deux phrases

**Problème :** Les TPE/PME sous-traitantes de livraison et montage de meubles (et les magasins indépendants qui les emploient) peinent à planifier leurs tournées, synchroniser les créneaux clients et tracer les livraisons/encaissements parce que leurs flux transitent à l'oral et sur WhatsApp entre 5 à 10 magasins sans outil métier adapté, ce qui leur coûte jusqu'à 2 livraisons perdues par camion et par jour, des litiges coûteux (casse/retours jusqu'à 100 €/article), un risque pénal sur les espèces (> 1 000 €) et la perte de contrats magasins.

**Solution :** **Tournio** est une plateforme open source légère qui transforme automatiquement les commandes multi-magasins (WhatsApp, PDF, formulaires) en tournées optimisées tenant compte du temps de montage, avec confirmation de créneau client, preuve de livraison numérique (ePOD), paiement sans espèces et réconciliation financière automatique.

---

## 2. Preuves terrain *(½ page max)*

* **Qui a été interrogé :**
  1. **[Prénom Nom — à renseigner avec accord RGPD, ou anonymisé si refus]**, chauffeur-livreur / monteur dans une TPE de livraison de meubles en Île-de-France (4 camions, ~5–6 magasins partenaires, en activité depuis 2019) — entretien approfondi d'1 h 11 mené le 29 novembre 2026 ([compte rendu](../../compte_rendu_entretien_livraison.md)).
  2. *[À COMPLÉTER avant le 11 déc. : 2 à 3 entretiens courts avec des gérants de TPE de livraison et/ou responsables de magasins de meubles indépendants — nom, fonction, organisation.]*
  3. *[À COMPLÉTER avant le 11 déc. : résultats du questionnaire terrain — X répondants (gérants livraison & magasins de meubles).]*
* **Nombre total :** **1 entretien long (1 h 11)** réalisé à ce stade *(objectif avant rendu final du 11 déc. : ≥ 4 entretiens + ≥ 15 réponses au questionnaire, répartis entre les 4 membres du groupe)*.
* **Ce que nous avons appris (faits vérifiés & remises en cause de nos hypothèses) :**
  * **Confirmé sur le terrain :** le tri manuel par département (ex. Seine-et-Marne 77) ignore les temps de trajet réels et le temps de montage variable, faisant chuter la productivité de **6 à 4 livraisons/jour** (pour ~70 €/jour de carburant/camion et ~110 €/jour de main-d'œuvre). Les horaires promis par les magasins sont désynchronisés de la tournée réelle (1–2 h d'attente ou reports au dimanche). Toute la traçabilité repose sur le défilement de groupes WhatsApp et la déclaration orale.
  * **Découverte majeure imprévue :** les livraisons payées à réception (*cash on delivery*) amènent les livreurs à transporter **plus de 3 000 € en espèces** (au-delà du plafond légal français de 1 000 €), exposant à des saisies policières et poursuites pénales (un collègue a déjà perdu > 3 000 €).
  * **Ce qui contredit notre hypothèse de départ :** nous pensions initialement que le blocage était uniquement l'absence d'un logiciel de routage abordable. Le terrain montre que **le frein principal est organisationnel et culturel** : un gérant à l'aise dans l'informel peut craindre la traçabilité fiscale/sociale, alors que **les magasins de meubles partenaires** subissent directement le risque d'annulation (commandes en ligne à ~1 800 €) et d'image dégradée — ce qui en fait des prescripteurs/payeurs potentiellement plus solides que les livreurs seuls.

**Liens vers les preuves :**
* [Compte rendu structuré de l'entretien n°1 (29/11/2026)](../../compte_rendu_entretien_livraison.md) *(diffusion soumise à accord de l'interlocuteur)*
* [Étude de marché et analyse produit chiffrée (IPEA / INSEE / benchmark)](../../etude_marche_et_produit.md)
* *[Lien Google Forms + export CSV des résultats à ajouter avant le 11 déc.]*

---

## 3. Carte des parties prenantes

```mermaid
flowchart TB
    subgraph DONNEURS["Donneurs d'ordre (Prescripteurs / Payeurs potentiels B2B)"]
        MAG["Magasins de meubles indépendants<br/>& e-commerçants (5-6 / TPE)<br/>🔥 Douleur : annulations (~1 800 €),<br/>retours (~100 €/art.), image dégradée"]
    end

    subgraph EXEC["Exécution dernier kilomètre (Cible opérationnelle)"]
        GER["Gérant TPE de livraison (4 camions)<br/>Décideur / Payeur potentiel<br/>🔥 Douleur : surcharge totale, zéro<br/>traçabilité, erreurs de comptes, perte de contrats"]
        LIV["Chauffeurs-livreurs / Monteurs<br/>Utilisateurs terrain (subissent le problème)<br/>🔥 Douleur : tournées non optimisées (4 vs 6/j),<br/>attente 1-2h, retenues casse, risque pénal cash >3 000 €"]
    end

    subgraph FINAUX["Bénéficiaires finaux"]
        CLI["Clients finaux (B2C en ligne & magasin)<br/>🔥 Douleur : retards, créneaux non respectés,<br/>litiges montage / étages (10 €/étage)"]
    end

    subgraph INFLUENCE["Influenceurs & Régulateurs"]
        REG["État / Police / ZFE Grand Paris<br/>Plafond espèces 1 000 €, Crit'Air 3,<br/>réforme facture électronique B2B"]
        CONC["Concurrents structurés (Trusk, TPE équipées)<br/>Pression qualité & prix sur les magasins"]
    end

    CLI -- "💸 Paiement commande<br/>(en ligne ou cash à la livraison)" --> MAG
    CLI -. "💸 Cash COD (>1 000 €)<br/>+ 10 €/étage sans ascenseur" .-> LIV
    MAG -- "💸 Paiement prestations<br/>(50 € livr. / 100 € montage)" --> GER
    MAG -- "Commandes via WhatsApp/tél.<br/>(sans API, horaires désynchro)" --> GER
    GER -- "💸 Paie journalière (~110 €/j)<br/>- retenues casse" --> LIV
    GER -- "Planning par département" --> LIV
    LIV -- "Livraison + Montage + Photo WhatsApp" --> CLI
    LIV -- "Remise cash + Preuves photo WhatsApp" --> GER
    LIV -. "Photos POD (groupe WhatsApp)" .-> MAG
    REG -. "Contrôles, saisies, amendes ZFE" .-> GER
    REG -. "Contrôles routiers, saisies cash" .-> LIV
    CONC -. "Capte les contrats si qualité faible" .-> MAG
```

---

## 4. Paysage concurrentiel

### Matrice de positionnement

**Justification des deux axes :**
* **Axe X — Adaptation au métier « Encombrants & multi-magasins TPE »** : prise en compte du temps de montage variable, import sans API (WhatsApp/PDF), tarification hybride (montage/étages) et réconciliation cash/magasins/paie.
* **Axe Y — Accessibilité TPE & Souveraineté (coût réduit + open source / auto-hébergeable)** : capacité d'une TPE de 4 camions à déployer et financer l'outil sans dépendance propriétaire lourde.

```mermaid
quadrantChart
    title Matrice de positionnement — Livraison d'encombrants (TPE/PME)
    x-axis "Générique (colis / routage seul)" --> "Spécialisé Meubles, Montage & Multi-magasins"
    y-axis "Cher / Fermé (Enterprise)" --> "Accessible TPE / Open Source"
    quadrant-1 "Cible Tournio (Spécialisé & Accessible)"
    quadrant-2 "Outils accessibles mais génériques"
    quadrant-3 "TMS PME/Enterprise colis"
    quadrant-4 "White Glove Enterprise (hors budget TPE)"
    "Statu quo (WhatsApp + Waze)": [0.22, 0.88]
    "Ma Petite Tournee (0 EUR)": [0.18, 0.78]
    "VROOM + OSRM (BSD-2)": [0.15, 0.65]
    "Fleetbase (AGPL-3.0)": [0.38, 0.58]
    "AntsRoute / Track-POD": [0.45, 0.35]
    "Urbantz / DispatchTrack": [0.85, 0.15]
    "Tournio (Cible)": [0.85, 0.85]
```

### Tableau comparatif (6 alternatives)

| Alternative | Type / Licence | Coût indicatif | Forces | Faiblesses face au terrain étudié |
| :--- | :--- | :--- | :--- | :--- |
| **1. Statu quo** *(WhatsApp + Waze + Oral)* | Informel | 0 € | Zéro friction d'adoption, déjà utilisé par tous les magasins et chauffeurs. | Aucune traçabilité, erreurs de comptes/paie, tournées sous-optimales, risque cash. |
| **2. Ma Petite Tournée** | Commercial (Freemium FR) | 0 € (cœur gratuit) | Ultra simple, en français, optimise l'ordre d'une tournée rapidement. | Aucun ePOD avancé, pas de gestion montage/étages, ni facturation multi-magasins ou suivi cash. |
| **3. AntsRoute / Track-POD** | Commercial SaaS PME | 34–74 €/véh./mois *(min. 3 sur Track-POD)* | Bon routage, créneaux SMS, ePOD photo/signature, suivi chargement. | Pensés pour le colis ou un flux unifié ; aucune ingestion WhatsApp sans API ni réconciliation multi-magasins/paie/casse. |
| **4. Urbantz / DispatchTrack** | Commercial Enterprise | Plusieurs k€/mois *(sur devis)* | Référence « White Glove » : livraison à 2, temps de montage, reprise emballages. | Hors de prix et beaucoup trop lourd à intégrer pour une TPE de 4 camions. |
| **5. Fleetbase** (`fleetbase/fleetbase`) | **Open Source (AGPL-3.0)** | Auto-hébergé (gratuit) / licence comm. | Plateforme logistique modulaire complète (dispatch, tracking, app livreur, ePOD). | Stack lourde (PHP/Ember) orientée devs/API ; aucun workflow métier meubles/montage ni capture WhatsApp/réconciliation TPE. |
| **6. VROOM + OSRM** (`VROOM-Project`) | **Open Source (BSD-2-Clause)** | Gratuit (auto-hébergé) | Moteur d'optimisation VRP/VRPTW ultra-rapide (C++), permissif et éprouvé. | Uniquement un moteur de calcul (API) : aucune interface, pas d'app livreur, pas de gestion métier. |

### Conclusion : créer un nouveau projet ou contribuer à un projet existant ?
Nous choisissons de **créer un nouveau projet open source (`Tournio`)** tout en **réutilisant la brique algorithmique open source VROOM + OSRM (BSD-2-Clause)** pour le calcul des tournées afin de ne pas réinventer le routage. Contribuer à **Fleetbase** (AGPL-3.0, PHP/Ember) n'est pas adapté car son architecture généraliste orientée développeurs/API est trop lourde pour des TPE non techniques travaillant sans intégration avec 5–6 petits magasins. **Tournio** comble l'angle mort identifié : une couche métier open source légère dédiée aux encombrants multi-magasins (ingestion WhatsApp/PDF, temps de montage, créneaux synchronisés, ePOD, paiement sans cash et réconciliation financière).

---

## 5. Déclaration d'usage de l'IA

L'IA a été utilisée dans ce jalon pour : (1) transcrire localement l'enregistrement audio d'1 h 11 de l'entretien terrain via `whisper.cpp` (`large-v3-turbo`), (2) structurer la synthèse de l'entretien, rechercher des données chiffrées sourcées (IPEA, INSEE, tarifs concurrents, licences open source) et mettre en forme les diagrammes Mermaid et la trame de ce `README.md` avec Antigravity (Gemini). L'entretien terrain, le choix de la problématique, la vérification des sources et les décisions de positionnement restent entièrement portés par l'équipe.

---

## 6. Contribution et regard critique

*(À compléter par chacun des 4 membres dans son fichier dédié de 10 lignes max.)*

* [Kastner Ivane — Contribution et regard critique](./kastner-ivane-contribution-critique.md)
* [Badirou Imane — Contribution et regard critique](./badirou-imane-contribution-critique.md)
* [Sow Yaya — Contribution et regard critique](./sow-yaya-contribution-critique.md)
* [Akinocho Waris — Contribution et regard critique](./akinocho-waris-contribution-critique.md)
