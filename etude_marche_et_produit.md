# Étude de marché & viabilité produit — Logiciel de gestion pour la livraison de meubles et d'encombrants (TPE/PME)

> [!IMPORTANT]
> **Verdict préliminaire (à froid) :**
> * **NO-GO** sur un *énième logiciel d'optimisation de tournées (TMS)* générique vendu à des TPE informelles : le marché est déjà occupé (du gratuit avec *Ma Petite Tournée* jusqu'aux leaders *AntsRoute*, *Track-POD*, *Urbantz*) et la cible la plus informelle est structurellement réfractaire à payer pour de la traçabilité.
> * **GO CONDITIONNEL (opportunité réelle à valider)** sur un positionnement de niche : **l'outil « WhatsApp-to-Cash » spécialisé encombrants/montage** (import sans API par IA + créneaux confirmés + paiement sans espèces + réconciliation financière multi-magasins), idéalement **distribué par les magasins de meubles indépendants** plutôt que vendu seul aux livreurs.

---

## 1. Analyse du marché français (Données 2024–2026)

### 1.1. Le marché sous-jacent : ameublement & e-commerce
* **Taille du marché du meuble en France (IPEA)** : **13,6 milliards d'euros TTC en 2025** (après 13,8 Md€ en 2024, soit un ralentissement de la baisse : -5,1 % en 2024 puis -1,8 % en 2025, lié au cycle immobilier).
* **Poids du e-commerce** : le digital représente environ **24 % des ventes de meubles** (~3,3 Md€). C'est précisément le segment le plus exigeant sur le dernier kilomètre (clients volatils, risque d'annulation immédiat en cas de retard).
* **Pression sur les marges & retours** : les taux de retour dans l'équipement de la maison atteignent **5 % à 15 %**, et un retour de meuble volumineux coûte jusqu'à **100 € par article** en coûts directs. La qualité de la livraison et du montage devient un levier direct de rentabilité pour les magasins.

### 1.2. La cible : l'écosystème des transporteurs légers (VUL < 3,5 t)
* **Tissu très atomisé (INSEE — code NAF 49.41B, fret de proximité et urbain)** :
  * Plus de **42 000 unités légales** en France (incluant micro-entrepreneurs et indépendants) ;
  * Environ **17 900 entreprises structurées** (suivies par les enquêtes sectorielles Ésane), complétées par les acteurs du déménagement/installation (NAF 49.42Z).
* **Estimation réaliste du marché adressable (TAM / SAM / SOM en France)** :

| Niveau | Périmètre | Volume estimé | Potentiel annuel (base 120 €/mois) |
| :--- | :--- | :--- | :--- |
| **TAM** | Toutes entreprises structurées de fret de proximité + déménagement en France | ~18 000 – 22 000 entreprises | ~26 – 32 M€ / an |
| **SAM** | TPE/PME de livraison d'encombrants (meubles, literie, électroménager, cuisines) de 2 à 20 camions, multi-donneurs d'ordre | ~2 000 – 4 000 entreprises | ~2,9 – 5,8 M€ / an |
| **SOM (3 ans)** | Cible réaliste capturable (Île-de-France puis grandes métropoles) — 5 % à 10 % du SAM | 150 – 350 entreprises | **216 k€ – 500 k€ ARR** |

> [!WARNING]
> **Point de vigilance business :** en restant **uniquement** sur les sous-traitants de meubles en France à ~100 €/mois, le plafond de revenus (SOM) reste modeste pour une startup ambitieuse. Pour atteindre un marché confortable (> 1–2 M€ ARR), il faut soit **élargir à tous les encombrants/installateurs** (électroménager, cuisines, matériel médical, matériaux), soit **monétiser aussi les magasins donneurs d'ordre** et les flux financiers (paiements, assurance casse).

### 1.3. Moteurs réglementaires favorables à la digitalisation (2025–2026)
Trois contraintes légales françaises poussent mécaniquement le secteur hors de l'informel :
1. **Plafond légal des espèces à 1 000 € (B2C & B2B)** : interdit de payer ou d'encaisser plus de 1 000 € en cash (et interdit de fractionner). Or un canapé ou une commande complète dépasse fréquemment ce seuil — créant le risque pénal majeur évoqué dans l'entretien.
2. **ZFE du Grand Paris (durcie depuis le 1er janvier 2025)** : interdiction en semaine (8h–20h) des utilitaires diesel **Crit'Air 3 et plus** (quasi tous les diesels d'avant 2011) à l'intérieur de l'A86. Les TPE doivent optimiser chaque kilomètre pour amortir le renouvellement de flotte.
3. **Réforme de la facturation électronique B2B** : les magasins partenaires vont progressivement exiger des factures dématérialisées conformes de leurs sous-traitants transporteurs, rendant le pilotage « à l'oral sur WhatsApp » intenable.

---

## 2. Benchmark concurrentiel (Ce qui existe déjà)

Le marché est **fortement occupé sur le routage pur**, mais **polarisé** entre des outils gratuits/colis et des plateformes grands comptes hors de prix.

| Catégorie | Acteurs clés | Tarification indicative | Points forts | Limites face à notre cas terrain |
| :--- | :--- | :--- | :--- | :--- |
| **Gratuit / Artisans** | **Ma Petite Tournée** | **0 €** (cœur gratuit) | Simple, en français, rapide pour ordonner une tournée | Pas de gestion montage, pas d'ePOD avancé, pas de réconciliation multi-magasins ni suivi cash/paie |
| **TMS PME (Colis / Interventions)** | **AntsRoute** *(FR)*<br>**OptimoRoute**<br>**Track-POD**<br>**Spoke (Circuit)** | 34–74 € HT/véh./mois<br>~35–49 $/chauf./mois<br>~49–69 $/chauf./mois *(min. 3)*<br>dès ~125 $/mois | Bon routage, créneaux, ePOD (photo/signature), suivi chargement (*Track-POD*) | Pensés pour le colis ou le flux unifié ; aucune gestion native de l'import **WhatsApp multi-magasins sans API**, des **forfaits montage/étages**, ni de la **paie journalière / retenue casse** |
| **TMS Transport TPE (e-CMR / Facturation)** | **Dashdoc**, **Iroad (Akanea)**, **Cargo-TMS**, **Routier TMS** | Sur devis / SaaS par user | Très forts sur l'e-CMR, l'affrètement, la marge et la facturation électronique | Orientés transport routier/palettes B2B, peu adaptés à la livraison B2C avec montage et relation client finale |
| **Enterprise / White Glove** | **Urbantz**, **DispatchTrack**, **Onfleet** | Dès **619 $/mois** (*Onfleet*) à plusieurs k€/mois | Gèrent nativement la livraison à 2, le montage, les volumes, la reprise | Inaccessibles en prix et trop lourds à déployer pour une TPE de 4 camions |
| **Opérateurs intégrés** *(concurrents indirects)* | **Trusk**, **Agediss**, **Cocolis Pro** | Commission / tarif à la course | Offre clé en main pour les enseignes (Miliboo, Emma, Beliani…) | Captent directement les gros e-commerçants et mettent la pression sur les petits livreurs indépendants |

---

## 3. Diagnostic Produit : où est le vrai « trou dans la raquette » ?

Si un gérant de 4 camions n'utilise pas *AntsRoute* (pourtant à ~150 €/mois pour 4 véhicules) ni même *Ma Petite Tournée* (gratuit), ce n'est pas uniquement une question de prix. L'entretien révèle **4 frictions non résolues par les outils standards** :

1. **La friction d'entrée de donnée (le « mur WhatsApp »)** : les 5–6 petits magasins partenaires n'ont pas d'API commune. Ils envoient des adresses, des captures d'écran, des bons papier ou des vocaux sur WhatsApp. Saisir manuellement 24 commandes/jour dans un TMS est une corvée que le gérant refuse.
2. **La désynchronisation triangulaire (Magasin ↔ Livreur ↔ Client)** : le magasin promet un horaire au client sans voir le planning du transporteur. Les outils classiques supposent que *celui qui vend est celui qui planifie*.
3. **L'économie réelle du terrain « Meuble »** :
   * Temps d'arrêt non standard (20 min pour un dépôt vs 1 h 30 pour une salle à manger + démontage canapé).
   * Règles tarifaires hybrides : livraison 50 €, montage 100 €, supplément 10 €/étage (pour le livreur), magasins « premium » tout inclus.
   * Gestion des risques : encaissement cash > 1 000 €, litiges clients, imputation de casse.
4. **Le « tout-en-un » back-office manquant** : pour un patron seul, un TMS seul ne suffit pas — il veut savoir à la fin du mois *combien chaque magasin lui doit*, *combien de liquide chaque chauffeur a encaissé*, *combien de jours payer à chaque livreur*, et *quels incidents ont coûté de l'argent*.

---

## 4. Analyse de viabilité : les 3 risques majeurs (pourquoi le projet peut échouer)

> [!CAUTION]
> Avant de coder quoi que ce soit, il faut regarder ces 3 risques en face — ce sont les raisons principales d'échec des SaaS B2B ciblant les petites entreprises de terrain.

1. **Le paradoxe de l'informel (Risque n°1 — Critique)** :
   Un gérant qui fonctionne au cash et à la paie journalière déclarée oralement **ne veut pas toujours de traçabilité totale**. Si ton produit lui fait peur sur le plan fiscal/social, il ne l'achètera pas, même s'il lui fait gagner 2 heures par jour.
   * *Conséquence* : il faut cibler les **TPE en croissance qui veulent se professionnaliser** (pour garder ou gagner des contrats magasins), et **éviter** les structures qui veulent rester dans l'ombre.
2. **Coût d'acquisition élevé (CAC) sur des micro-clients** :
   Vendre un SaaS à 100–150 €/mois en faisant du porte-à-porte auprès de gérants injoignables qui conduisent ou gèrent des urgences coûte très cher en temps commercial, avec un risque de désabonnement (churn) élevé.
3. **Concurrence asymétrique** :
   Si tu proposes juste du routage + photo, tu es en frontal contre *Ma Petite Tournée* (0 €) et *AntsRoute* (~34 €/véhicule). Tu ne peux pas gagner sur l'algorithme de routage seul.

---

## 5. Deux scénarios de positionnement produit viables

```mermaid
flowchart LR
    subgraph S1["Scénario A : Vendu aux TPE de livraison (Bottom-up)"]
        A1["Capture IA WhatsApp/PDF"] --> A2["Planning + Temps montage"]
        A2 --> A3["App livreur (ePOD + Lien CB)"]
        A3 --> A4["Réconciliation Cash / Magasins / Paie"]
    end

    subgraph S2["Scénario B : Vendu aux Magasins de meubles (Top-down — Recommandé)"]
        B1["Magasin indépendant (acheteur SaaS)"] --> B2["Portail créneaux & suivi client marque blanche"]
        B2 --> B3["App gratuite imposée aux sous-traitants livreurs"]
        B3 --> B4["Preuves photo marketing + Avis client + Facturation auto"]
    end
```

### Comparaison des deux modèles

| Critère | Scénario A — OS « WhatsApp-to-Cash » pour livreurs | Scénario B — Plateforme Livraison vendue aux Magasins indépendants |
| :--- | :--- | :--- |
| **Qui paie ?** | Le gérant de la TPE de livraison (99–199 €/mois) | Les magasins de meubles indépendants / e-commerçants (149–399 €/mois) |
| **Douleur résolue** | Perte de temps, erreurs de comptes, risque cash, perte de contrats | Annulations clients (panier 1 500 €+), mauvaise image, litiges, absence de suivi temps réel |
| **Disposition à payer** | Faible à moyenne (très sensible au prix, crainte de la formalisation) | **Forte** (ils paient déjà du marketing, un site web et des commerciaux) |
| **Effet réseau / viralité** | Faible (1 vente = 1 TPE) | **Fort** : 1 magasin embarque ses 2–3 sous-traitants, qui livrent eux-mêmes 5 autres magasins |
| **Différenciation clé** | Zéro saisie manuelle (WhatsApp/photo → tournée) + réconciliation cash/paie | Pont clé en main entre petits magasins et petits livreurs (le « Urbantz des magasins indépendants ») |

---

## 6. Protocole de validation terrain (Plan d'action sur 2 à 3 semaines)

Ne te base **jamais** sur un seul entretien (et surtout pas uniquement sur le point de vue d'un salarié/livreur : ce n'est pas lui qui signe le chèque). Voici la démarche rigoureuse pour trancher **Go / No-Go** :

### Étape 1 — 20 entretiens ciblés (méthode *The Mom Test*)
* **10 gérants de TPE de livraison de meubles/encombrants** (pas seulement des livreurs) en Île-de-France (zone Sarcelles, Garges, Aubervilliers, Bonneuil, Gennevilliers, etc.).
* **10 gérants/responsables logistiques de magasins de meubles indépendants** (boutiques de canapés, literie, mobilier importé Turquie/Pologne, pure players locaux).

**Questions à poser (sans pitcher ton idée au début) :**
* *Aux gérants de livraison* : « Racontez-moi comment vous avez organisé les tournées d'hier, étape par étape ? » • « Combien vous ont coûté les litiges, casses ou reports le mois dernier ? » • « Comment faites-vous les comptes avec vos magasins à la fin du mois ? » • « Avez-vous déjà testé un logiciel ? Pourquoi l'avez-vous arrêté ? »
* *Aux magasins de meubles* : « Quel est votre plus gros problème aujourd'hui après la vente d'un canapé ? » • « Combien d'annulations ou de litiges livraison avez-vous par mois ? » • « Comment suivez-vous vos sous-traitants aujourd'hui ? »

### Étape 2 — Critères objectifs de Go / No-Go
Avant de développer une application complète, teste une **maquette cliquable** (ou un MVP no-code) avec des critères stricts :

* **GO** si :
  * Au moins **60 %** des interlocuteurs citent spontanément les mêmes 2–3 douleurs majeures (désynchro créneaux, saisie/WhatsApp, litiges/cash, réconciliation).
  * Au moins **3 à 5 entreprises** acceptent de faire un **pilote réel sur 1 mois** (idéalement payant, même à 50–100 €, ou avec engagement écrit).
* **PIVOT** si :
  * Les livreurs refusent de payer mais les **magasins** sont prêts à financer l'outil pour sécuriser leurs livraisons → basculer sur le **Scénario B**.
* **NO-GO** si :
  * Les gérants sont satisfaits de WhatsApp + *Ma Petite Tournée* (gratuit) et personne ne veut changer ses habitudes ni payer.

---

## 7. Synthèse pour tes prochaines décisions

1. **L'opportunité existe**, mais **pas comme un simple GPS/optimiseur de tournées** (marché déjà commoditisé).
2. La vraie valeur réside dans la **couche métier + financière + zéro friction** spécifique aux **encombrants multi-magasins** (capture WhatsApp par IA, créneaux synchronisés, paiement sans cash, réconciliation magasins/livreurs).
3. Le **Scénario B (vendre aux magasins indépendants qui embarquent leurs livreurs)** est économiquement bien plus solide que le Scénario A seul.
4. La prochaine étape la plus rentable est d'aller interviewer **des décideurs (gérants de livraison + gérants de magasins)** pour vérifier qui ressent la douleur assez fort pour payer.
