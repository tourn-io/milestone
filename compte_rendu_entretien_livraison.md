# Compte rendu d'entretien — Analyse d'une PME de livraison et montage de meubles en Île-de-France

> [!NOTE]
> Ce document synthétise un entretien exploratoire d'1 h 11 mené auprès d'un chauffeur-livreur / monteur afin d'analyser le fonctionnement opérationnel, les blocages terrain et les axes de structuration d'une entreprise de livraison de meubles (dans l'optique de formuler une problématique d'étude de cas / mémoire).

---

## 1. Fiche synthétique de l'entreprise étudiée

| Élément | Détails issus de l'entretien |
| :--- | :--- |
| **Activité** | Livraison et montage de meubles volumineux (canapés, lits, salles à manger, armoires, tables basses) en sous-traitance B2B2C |
| **Ancienneté** | En activité depuis ~2019 |
| **Zone couverte** | Toute l'Île-de-France (Paris 75, 77, 78, 91, 94, etc.) |
| **Clients donneurs d'ordre** | 5 à 6 magasins de meubles partenaires (meubles souvent importés de Turquie et de Pologne) |
| **Flotte & capacité** | ~4 camions (anciens véhicules diesel), objectif de **6 livraisons / jour / camion** |
| **Structure organisationnelle** | Très informelle et hyper-centralisée autour du gérant (aucun ERP/TMS, suivi via WhatsApp et oral) |
| **Coûts & tarifs clés** | Carburant : ~70 €/jour/camion • Livreur journalier : ~110 €/jour • Livraison simple : ~50 € • Livraison avec montage : forfait 100 € • Port sans ascenseur : 10 €/étage (pour le livreur) |

---

## 2. Processus opérationnel actuel

```mermaid
flowchart TD
    A["Commande client (en ligne ou magasin)"] --> B["Magasin transmet adresses & options"]
    B --> C["Tri manuel par département + IA ponctuelle"]
    C --> D["Chargement camion (ordre LIFO : 1er client au rideau)"]
    D --> E["Navigation Waze + appel client 20-25 min avant"]
    E --> F{"Client présent & accès OK ?"}
    F -- "Oui" --> G["Livraison / Montage + vérification client"]
    G --> H["Bon coché + Photo/Vidéo sur groupe WhatsApp"]
    H --> I["Encaissement espèces (si paiement à la livraison)"]
    F -- "Non / Retard / Désynchro horaire" --> J["Attente 1-2 h sur place OU report négocié (souvent dimanche)"]
```

### Règles de priorisation
1. **Priorité magasin (« clients premium »)** : certains magasins exigeants imposent une livraison le jour même sans retour possible, quelle que soit l'heure, et incluent la montée en étage dans leur prestation.
2. **Priorité absolue aux commandes en ligne** : un acheteur e-commerce n'a pas vu le produit et risque d'annuler ou de soupçonner une arnaque en cas de retard. À l'inverse, un client passé en magasin est jugé plus facile à faire patienter. Cette règle prime parfois sur la logique géographique, même si elle impose un long détour.

### Modalités de prestation & preuve de livraison
* **Sans montage (~50 €)** : dépôt au pied de l'immeuble ou dans l'appartement selon le standing du magasin partenaire.
* **Avec montage (forfait 100 €)** : prix fixe quelle que soit la complexité (d'un simple vissage de pieds jusqu'au montage complet d'une armoire en kit).
* **Montée sans ascenseur** : si le meuble ne rentre pas dans l'ascenseur, le livreur n'est pas tenu de monter les escaliers, sauf accord sur un supplément de **10 € par étage** (mentionné sur la facture et conservé par le livreur) — hors magasins premium.
* **Preuve de livraison (POD)** : signature/cochage d'un bon de livraison (articles livrés, manquants, heure d'arrivée) accompagné de **photos/vidéos** envoyées sur un groupe WhatsApp réunissant livreurs et commerciaux des magasins. Ces visuels servent à la fois de preuve anti-litige et de support marketing pour les magasins.

---

## 3. Diagnostic des dysfonctionnements majeurs

### 3.1. Planification & optimisation des tournées
* **Découpage géographique naïf** : les tournées sont regroupées par département (ex. tous les clients du 77 ou du 78 ensemble) sans tenir compte de l'étendue réelle des départements (ex. Melun vs Fontainebleau vs Bussy-Saint-Georges en Seine-et-Marne) ni des embouteillages aux heures de pointe.
* **Quota rigide déconnecté de la charge réelle** : l'objectif de 6 livraisons/jour ne tient pas compte du volume des commandes ni du temps de montage. Une commande complète (canapé + lit + salle à manger + table basse) ou un binôme avec un nouveau livreur peut réduire la tournée réelle à 4 livraisons.
* **Désynchronisation des créneaux horaires** : les magasins promettent parfois un horaire au client (ex. 18 h) qui ne correspond pas à l'ordre généré pour la tournée (ex. 15 h). Les livreurs se retrouvent contraints d'attendre 1 à 2 heures sur place ou de négocier un report (notamment le dimanche).

### 3.2. Risques terrain, matériel et relation client
* **Contraintes d'accès et gabarit des meubles** : bornes piétonnes ou accès pompiers obligeant à porter sur de longues distances ; canapés importés (Turquie/Pologne) surdimensionnés par rapport aux portes et escaliers français, obligeant parfois à démonter intégralement le meuble puis à le remonter dans le salon (risque de tacher un tissu blanc, déchirer du velours ou fragiliser la visserie).
* **Transfert intégral du risque financier sur le livreur** : toute casse produit ou dégât dans le logement (ex. rayure murale impliquant un devis de peinture complet) est directement retenue sur le salaire du livreur.
* **Litiges et incidents** : tentatives de fraude client (cas rapporté d'un client ayant dissimulé le canapé chez lui par une autre entrée puis nié la livraison, nécessitant l'intervention de la police), barrière de la langue et épisodes ponctuels de comportements racistes.
* **Déficit d'image professionnelle** : camions vieillissants, absence de tenue uniforme (livreurs en jogging/babouches) et manque d'accompagnement relationnel, ce qui fragilise la réputation des magasins partenaires (qui peuvent réduire les volumes confiés en cas de plaintes répétées).

### 3.3. Risques légaux et financiers critiques

> [!WARNING]
> **Le point le plus critique identifié sur le terrain concerne le transport d'espèces.**
> Pour les commandes réglées à la livraison (*cash on delivery*), les livreurs se retrouvent régulièrement avec **plus de 3 000 € en liquide** sur eux. En cas de contrôle routier approfondi (excès de vitesse, infraction), le dépassement du seuil légal d'espèces (1 000 €) expose le chauffeur à une saisie des fonds, une suspicion de blanchiment, une garde à vue et l'inscription au casier judiciaire — un précédent ayant déjà coûté plus de 3 000 € à un collègue.

* **Conformité flotte (ZFE / diesel)** : utilisation d'anciens camions diesel dans Paris, incidents liés aux liquides anti-pollution, amendes et risques de suspension de permis jusqu'à 3 mois.

### 3.4. Gouvernance, traçabilité et système d'information (cause racine)
* **Hyper-centralisation** : le gérant cumule à lui seul le dispatching, la confirmation client, le SAV/retours, la finance, la gestion de flotte et l'administratif.
* **Zéro traçabilité structurée** : aucun logiciel métier, aucun CRM, ni même de tableur Excel. L'historique repose sur le défilement de conversations WhatsApp et sur la mémoire orale (le gérant demande oralement au livreur combien de jours il a travaillés pour le payer, ou combien d'espèces il a encaissées la semaine précédente).
* **Pilotage à l'aveugle** : incapacité à mesurer précisément les coûts journaliers, la rentabilité par magasin, les taux de refus ou les motifs d'incidents.
* **Absence de boucle de feedback** : l'entreprise ne collecte aucun avis client sur ses livreurs (seuls les magasins mesurent la satisfaction).

---

## 4. Pistes de structuration et recommandations

| Horizon | Axe | Actions concrètes |
| :--- | :--- | :--- |
| **Court terme** *(Quick wins)* | **Traçabilité & Data** | Mettre en place une base de données structurée (tableur normalisé puis outil dédié) consignant chaque jour : date, camion, carburant, espèces encaissées, magasin, statut (livré/refusé/reporté), motif d'incident et retours magasins. |
| **Court terme** | **Sécurisation des paiements** | Remplacer progressivement le paiement en espèces par des terminaux mobiles (TPE) ou liens de paiement sécurisés pour éliminer le risque pénal et financier. |
| **Moyen terme** | **Outillage logistique (TMS)** | Adopter un logiciel d'optimisation de tournées intégrant les temps de trajet réels, les fenêtres horaires confirmées en amont et un temps de montage estimé par typologie de meuble. |
| **Moyen terme** | **Organisation & Qualité** | Séparer les fonctions clés (confirmation créneaux/SAV, comptabilité/suivi cash, dispatching). Instaurer une tenue professionnelle, un protocole photo/POD digitalisé et un système de notation client post-livraison. |
| **Long terme** | **Stratégie & Croissance** | Mener un diagnostic SWOT face à la montée de concurrents mieux structurés ; moderniser la flotte (critères ZFE/RSE) ; étudier des relais de croissance (intégration verticale vers la vente de meubles ou exportation du modèle logistique/montage vers des marchés moins digitalisés en Afrique subsaharienne). |

---

## 5. Angles de problématique possibles (mémoire / étude de cas)

Si cet entretien sert à faire valider une problématique auprès d'enseignants, voici trois angles particulièrement porteurs :
1. **Transformation digitale & logistique du dernier kilomètre** : *Comment la digitalisation de la planification (TMS) et de la traçabilité (POD, suivi financier) peut-elle améliorer la rentabilité et la qualité de service d'une PME de livraison de meubles en Île-de-France ?*
2. **Passage de l'informel au formel dans une TPE/PME de services** : *Quels leviers organisationnels et managériaux permettent de structurer une entreprise de sous-traitance logistique hyper-centralisée sans freiner sa réactivité terrain ?*
3. **Gestion des risques et expérience client B2B2C** : *Comment maîtriser les risques opérationnels, financiers et d'image du dernier kilomètre lorsque le sous-traitant logistique devient le principal point de contact physique du e-commerce ?*
