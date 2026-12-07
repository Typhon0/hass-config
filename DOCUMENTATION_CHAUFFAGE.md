# 📖 Documentation Complète du Système de Chauffage & Eau Chaude Sanitaire

> **Chaudière :** Viessmann Vitrocrossal 300 CU3A (Gaz à condensation au sol)  
> **Gestionnaire domotique :** Home Assistant 2024+  
> **Intégration :** ViCare (API Cloud Viessmann) & Zigbee (Vanne thermostatique)  
> **Dernière mise à jour :** 07 Décembre 2026

---

## Table des Matières
1. [Architecture Globale & Matérielle](#1-architecture-globale--matérielle)
2. [Caractéristiques Thermiques du Bâtiment (Enveloppe & Inertie)](#2-caractéristiques-thermiques-du-bâtiment-enveloppe--inertie)
3. [Loi d'Eau & Rendement de Condensation](#3-loi-deau--rendement-de-condensation)
4. [Algorithme de Régulation du Chauffage](#4-algorithme-de-régulation-du-chauffage)
5. [Gestion de la Vanne Connectée & Anti-Étranglement](#5-gestion-de-la-vanne-connectée--anti-étranglement)
6. [Eau Chaude Sanitaire (ECS) & Anti-Légionelle](#6-eau-chaude-sanitaire-ecs--anti-légionelle)
7. [Détection d'Aération Sécurisée](#7-détection-daération-sécurisée)
8. [Télémétrie, Alertes & Anti-Court-Cycle](#8-télémétrie-alertes--anti-court-cycle)
9. [Cartographie des Entités & Fichiers de Configuration](#9-cartographie-des-entités--fichiers-de-configuration)

---

## 1. Architecture Globale & Matérielle

```mermaid
flowchart TD
    subgraph Chaudière Viessmann Vitrocrossal 300 CU3A
        Bruleur["Brûleur modulant Matrix (gaz naturel)"]
        Echangeur["Échangeur Inox-Radial (condensation)"]
        BallonECS["Ballon Vitocell 100 (200L émaillé Ceraprotect)"]
        Regul["Régulation Vitotronic / ViCare API"]
    end

    subgraph Pièces de la Maison
        Salon["Salon (RDC) : Murs pierre Jaumont 50cm (forte inertie)<br>Radiateurs ouverts + Sonde thermo_2"]
        Chambre["Chambre (Combles aménagés) : Zéro mur pierre, sous toiture isolant mince (faible inertie)<br>Vanne Zigbee thermostat1 + Sonde thermo_1"]
        Bureau["Bureau (Combles aménagés) : Zéro mur pierre, sous toiture (faible inertie)<br>Radiateur Type 22 manuel"]
    end

    subgraph Home Assistant Core
        HeatingManager["packages/heating_manager_bedroom.yaml<br>• Hystérésis dynamique 0.4°C<br>• Temps min chauffe 15 min<br>• Actionneur TRV pur + sécurité blocage<br>• ECS 19h-22h + Anti-légionelle dimanche"]
        AutoCurve["packages/heating_curve_autotuning.yaml<br>• Croisière météo +3 / +4 / +2<br>• Pente auto 20h30 (1.1–1.3)"]
        Telemetry["packages/vitrocrossal_telemetry.yaml<br>• Suivi allumages & durée cycle<br>• Efficacité condensation"]
    end

    Regul <-->|API ViCare Cloud| HeatingManager
    Regul <-->|Loi d'eau auto| AutoCurve
    Chambre <-->|Zigbee / ZHA| HeatingManager
    Salon -->|Température ambiante| HeatingManager
    HeatingManager --> Telemetry
```

### Caractéristiques physiques :
- **Chaudière :** Viessmann Vitrocrossal 300 CU3A avec brûleur hémisphérique Matrix (puissance modulante ~4,5 à 23,6 kW PCS, régulation Vitotronic 200).
- **Codage antigel Vitotronic (`A3`) :** réglé physiquement à **`-4 °C`** (`A3:-4`, 30/11/2026) afin d'éviter le maintien en rotation du circulateur et les courts-cycles antigel en veille `dhw` entre `-4 °C` et `+1 °C` extérieurs.
- **Préparateur ECS :** Viessmann Vitocell 100 vertical de **200 Litres** (cuve en acier émaillé Ceraprotect, isolation thermique intégrale en mousse rigide de polyuréthane, serpentin de chauffe interne plongeant jusqu'au fond).
- **Circulateur Chauffage (circuit radiateurs) :** **Grundfos ALPHA3 32-40 180** réglé sur **`AUTOADAPT`** (suivi via `binary_sensor.vitrocrossal_300_cu3a_circulation_pump`).
- **Circulateur Charge Ballon ECS :** **Grundfos ALPHA2 32-60 180** réglé sur **vitesse constante `III`** (validé le 07/12/2026 — évite le plafonnement à `82 °C` et le bridage d'`AUTOADAPT`, charge 200 L en ~32 min à `~69 °C` chaudière ; suivi via `binary_sensor.vitrocrossal_300_cu3a_dhw_pump`, à ne pas confondre avec le relais à vide `dhw_circulation_pump`).
- **Clapet anti-retour / anti-thermosiphon :** posé (décembre 2026) pour bloquer la circulation parasite par thermosiphon lorsque le circulateur est coupé.
- **Mode ViCare de veille :** `dhw` (Eau Chaude Sanitaire seule). Quand aucune pièce ne demande de chauffage, la chaudière bascule en `dhw` : le circulateur de chauffage s'arrête, évitant les pertes d'énergie électrique et la déperdition thermique dans les tuyaux.
- **Mode ViCare de chauffe :** `forcedNormal` (Chauffage actif + ECS).
- **Quotas Cloud ViCare :** Viessmann impose une limite de ~1450 requêtes/jour. Le système intègre des filtres anti-rebond stricts (temporisation minimum de 10 à 15 minutes entre changements de mode) pour ne pas saturer l'API.

---

## 2. Caractéristiques Thermiques du Bâtiment (Enveloppe & Inertie)

La compréhension de la physique du bâtiment est fondamentale pour appréhender le comportement thermique de la maison et la régulation mise en place :

```mermaid
flowchart LR
    subgraph Salon (RDC)
        P1["Murs Pierre de Jaumont (40-50 cm)"] --> P2["Batterie thermique massive"]
        P2 --> P3["Déphasage lent (10 à 14h)<br>Température très stable"]
    end

    subgraph Chambre (Combles)
        T1["Toiture : Isolant mince réflecteur"] --> T2["Capacité thermique quasi-nulle"]
        T2 --> T3["Refroidissement rapide dès coupure<br>Appels fréquents la nuit"]
    end
```

### A. Murs en Pierre de Jaumont (40 à 50 cm d'épaisseur, sans isolation)
- **Matériau :** Calcaire oolithique traditionnel lorrain (pierre jaune de Jaumont).
- **Inertie thermique colossale :** Avec une épaisseur de 40 à 50 cm, la masse volumique des murs emmagasine une quantité considérable de calories (déphasage de 10 à 14 heures). Le rez-de-chaussée (salon) conserve ainsi une température très stable et amortit fortement les variations extérieures.
- **Conséquence régulation :** Ne jamais abaisser brutalement la consigne en journée (ex. 12°C ou 14°C). Réchauffer des dizaines de tonnes de pierre froide obligerait la chaudière à tourner à pleine puissance pendant des heures sans condenser. La consigne éco/absence à 16°C est le point d'équilibre parfait.

### B. Combles Aménagés (Chambre et Bureau) : Zéro Mur en Pierre, Faible Inertie sous Toiture
- **Structure physique :** La chambre et le bureau sont tous les deux situés dans les **combles aménagés** à l'étage. **Ces pièces ne dépendent pas des murs en pierre de Jaumont** du rez-de-chaussée : elles sont délimitées par des cloisons légères et les rampants de toiture équipés d'un complexe isolant mince thermo-réflecteur multicouche (sans masse thermique lourde).
- **Inertie quasi-nulle :** Contrairement au salon qui dispose de 30 tonnes de pierre pour stocker la chaleur, les combles n'ont aucune capacité de stockage thermique passif.
- **Conséquences directes sur la régulation :**
  1. **En cas d'absence :** La chambre descend rapidement vers 15,8°C – 16,0°C car il n'y a pas de pierre pour rayonner la chaleur. Il est inutile de maintenir un palier intermédiaire à 18,5°C pour la chambre (ce palier est strictement réservé au salon pour ses murs en pierre).
  2. **Relance rapide :** À l'inverse, dès que le radiateur de 1 150 W chauffe avec le clapet grand ouvert, la chambre remonte très vite en température car il n'y a que le volume d'air et peu de masse à réchauffer.
  3. **Détection d'aération :** C'est ce refroidissement rapide qui avait provoqué par le passé de faux positifs lors des arrêts chaudière (seuil calibré à -1,8°C en 6 min pour distinguer une vraie ouverture de fenêtre).
  4. **Pilotage de nuit :** La chambre est la pièce de référence nocturne car elle subit directement le refroidissement sous toiture dès que le chauffage se coupe.

### C. Menuiseries
- Double vitrage performant sur l'ensemble du logement, éliminant les courants d'air parasites et limitant les ponts thermiques aux fenêtres.

### D. Inventaire Physique des Émetteurs (Radiateurs & Surfaces)

Tous les radiateurs en acier sont des modèles compacts panneau double avec ailettes de convection (Type 22 standard premier prix, épaisseur 10 cm) :

| Pièce | Surface | Émetteur (Dimensions cm) | Type & Réglage Robinet | Puissance Nominale ($\Delta T 50$) | Puissance Réelle à 38°C (Ce matin) | Puissance Réelle à 52°C (Relance) |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: |
| **Salon** | **30 m²** | 2× Acier Type 22 (120 × 60.5 × 10) | Têtes manuelles sur **5** (100% ouvert) | $2 \times 2\,000\text{ W} = \mathbf{4\,000\text{ W}}$ | $\approx 1\,110\text{ W}$ *(Déficit)* | $\approx \mathbf{2\,170\text{ W}}$ *(Chauffe vive)* |
| **Cuisine** | **20 m²** | 1× Acier Type 22 (120 × 60.5 × 10) | Tête manuelle sur **5** (100% ouvert) | $\mathbf{2\,000\text{ W}}$ | $\approx 555\text{ W}$ | $\approx \mathbf{1\,085\text{ W}}$ |
| **Chambre** *(Sous toit)* | **15 m²** | 1× Acier Type 22 (100 × 40.5 × 10) | Tête connectée Zigbee (`thermostat1`) | $\mathbf{1\,150\text{ W}}$ | $0\text{ W}$ *(Fermée à 16°C)* | $\approx \mathbf{625\text{ W}}$ *(Ouverte à 22°C)* |
| **Bureau** *(Sous toit)* | **15 m²** | 1× Acier Type 22 (100 × 40.5 × 10) | Tête manuelle sur **2** (~16°C bridé) | $\mathbf{1\,150\text{ W}}$ | $\approx 50\text{ W}$ *(Très bridé)* | $\approx \mathbf{150\text{ W}}$ |
| **Salle de bain** | **7 m²** | Sèche-serviette classique | Tête manuelle **ouverte à fond** | $\mathbf{500\text{ W}}$ | $\approx 140\text{ W}$ | $\approx \mathbf{270\text{ W}}$ |
| **TOTAL MAISON** | **87 m²** | **6 émetteurs hydrauliques** | — | **$\approx 8\,800\text{ W}$** | **$\approx 1\,850\text{ W}$** | **$\approx 4\,300\text{ W}$** |

#### Démonstration Thermodynamique Clé :
- **Pourquoi l'eau tiède (38°C) faisait court-cycler la chaudière :**  
  À 38°C d'eau, la maison n'absorbait que **1,85 kW**, alors que la chaudière Vitrocrossal ne peut pas descendre sous son minimum de **4,0 kW**. L'excédent de $+2,15\text{ kW}$ surchauffait l'échangeur en 3 minutes $\rightarrow$ arrêts perpétuels (8 cycles/h).
- **Pourquoi l'eau à 52°C tourne en continu (zéro court-cycle) :**  
  À 52°C d'eau, les radiateurs dissipent **$\approx 4,3\text{ kW}$**, soit plus que le minimum technique de la chaudière (4,0 kW). Le brûleur peut donc moduler en continu à 18% sans jamais couper.

---

## 3. Loi d'Eau & Auto-Tuning Autonome (Zéro-Intervention)

La température de l'eau envoyée dans les radiateurs est pilotée de manière **100% autonome** par le package `packages/heating_curve_autotuning.yaml` selon une architecture à double boucle thermodynamique. L'utilisateur n'a plus jamais besoin d'ajuster ou de vérifier manuellement la pente ou le parallèle.

### A. Architecture de Contrôle à Double Boucle
| Boucle | Grandeur | Plage | Comportement physique |
| :--- | :--- | :--- | :--- |
| **Boucle Rapide** (Intra-journalière) | **Parallèle (Shift)** | `+2` à `+6` | **Relance Boost (+6)** en demi-saison si $T_{\text{ext}} > 3^\circ\text{C}$ et déficit $\ge 0.4^\circ\text{C}$ (**+4** si $T_{\text{ext}} \le 0^\circ\text{C}$, ou dès $\ge 5$ allumages/h).<br>**Croisière météo-adaptative** dès que le salon approche sa cible ($\ge \text{cible} - 0.5^\circ\text{C}$) en journée (`salon_target >= 18.5°C`) avec $< 3$ allumages/h : **`+3`** en très grand froid ($T_{\text{ext}} \le -4^\circ\text{C}$), **`+4`** entre $-4^\circ\text{C}$ et $+16^\circ\text{C}$ (bloquée la nuit pour éviter le cumul avec l'abaissement $17^\circ\text{C}$ et les courts-cycles sous $45^\circ\text{C}$).<br>**Plancher Éco (+2)** en absence forcée, absence auto $\ge 4\text{h}$ ou hors saison ($T_{\text{ext}} > 16^\circ\text{C}$). |
| **Boucle Lente** (Saisonnière) | **Pente (Slope)** | `1.10` à `1.30`<br>*(Nominal : `1.20`)* | Calibrée sur l'enveloppe en pierre de Jaumont. Auto-ajustement passif à **20h30** (en présence et uniquement sur consigne confort $\ge 18.5^\circ\text{C}$) par pas de $\pm 0.1$ en cas de grand froid ($T_{\text{ext}} \le 3.5^\circ\text{C}$) avec notification push sur iPhone. En demi-saison, la pente reste strictement verrouillée. |

### B. Prise en compte de la Priorité Ballon ECS (200L) & Dissipation Douce Post-ECS
Pendant la charge prioritaire du ballon sanitaire Vitocell 100 (`binary_sensor.vitrocrossal_300_cu3a_dhw_charging == 'on'`), Viessmann coupe le circulateur de chauffage. À la fin de la charge (corps de chauffe à 65-75°C), le chauffage bascule en circulation immédiate si la maison est en demande, mais l'impulsion boost ViCare à 21°C est strictement bloquée tant que $T_{\text{départ}} > 50^\circ\text{C}$ (consigne ambiante plafonnée à 19.0°C). Le circulateur diffuse ainsi les calories gratuites résiduelles dans les radiateurs en douceur sans allumer le brûleur en surchauffe locale.

### C. Protection Quotas API ViCare & Sécurité
- Délai minimal de **45 minutes** entre deux écritures ViCare pour respecter le quota journalier (~1450 requêtes).
- Plafond absolu de sécurité : Shift max `+6` en demi-saison (`+4` sous 0°C), Pente max `1.30`. Consigne ViCare normale calée sur la cible physique (surélévation temporaire à 21°C en cas de retard >= 0.4°C).

---

## 4. Algorithme de Régulation du Chauffage

L'automatisation principale est localisée dans [`packages/heating_manager_bedroom.yaml`](file:///root/config/packages/heating_manager_bedroom.yaml) sous l'alias **`Gestion Chauffage Intelligente ViCare`**.

### A. Consignes Cibles par Pièce

1. **Chambre (sous toiture mal isolée) :**
   - **Mode Sommeil** (23h59 – 08h00, `schedule.schedule_chauffage_chambre` actif ET présence) : `17.0°C` (réglable via `input_number.heating_chambre_sleep`).
   - **Mode Éco / Absence** (08h00 – 23h59 ou absence $\ge 2\text{h}$ / forcée) : `16.0°C` (`input_number.heating_chambre_eco`) avec déclenchement sous `15.6°C` (deadband 0.4°C).
   - **Pilotage pur par sonde murale :** La vanne Aqara E1 (`climate.thermostat1`) est pilotée comme un actionneur pur (`25.0°C` ouvert à 100 % / `cible - 2°C` fermé) d'après `sensor.thermo_1_temperature` uniquement.

2. **Salon :**
   - **Sortie Courte (< 2h, ex: muscu, courses)** (`zone.home == 0` et durée < 2h, hors absence forcée) : **Pas de coupure**, maintien sur la consigne normale pour préserver l'inertie des 30 tonnes de pierre de Jaumont et éviter toute surconsommation de relance.
   - **Absence Moyenne (2h à 4h)** (`zone.home == 0` et `2h <= durée < 4h`) : `18.0°C` (`input_number.heating_salon_away_short`).
   - **Absence Prolongée (>= 4h, ex: journée complète)** (`zone.home == 0` et durée >= 4h) : `16.0°C` (`input_number.heating_salon_away`).
   - **Absence Prolongée Forcée (Week-end / Vacances / Longue absence prévue)** : Déclenchable manuellement à tout moment via l'interrupteur `input_boolean.chauffage_mode_absence_forcee` sur le dashboard **Énergie & Maison** (vues Gaz & Chaudière).
     - **Actions immédiates :** Abaissement immédiat salon à `16.0°C`, chambre à `16.0°C`, coupure immédiate de la chauffe ECS (cible ballon à `10°C`).
     - **Préchauffage intelligent :** Sélecteur optionnel de date/heure de retour (`input_datetime.chauffage_retour_prevu`) relançant réellement le chauffage confort **3 heures avant** l'arrivée (`retour_imminent_chauffage`) pour vaincre l'inertie de la pierre de Jaumont même avant votre arrivée physique.
     - **Désactivation de sécurité :** Dès le retour physique au domicile (`zone.home > 0`), le mode est automatiquement désactivé avec reprise immédiate du planning de confort et du créneau ECS (`19h00–22h00`, sans rattrapage `06h00` en semaine).
     - **Notifications :** Alerte iPhone avec récapitulatif à l'activation et au retour.
   - **Jour (08h00 – 18h00)** : `19.0°C` (`input_number.heating_salon_day`).
   - **Soir (18h00 – 21h30)** : `19.0°C` (`input_number.heating_salon_evening`).
   - **Nuit (21h30 – 08h00)** : `17.0°C` (`input_number.heating_salon_night`).
   - **Relance Dynamique Anti-Surchauffe** : Impulsion `21.0°C` uniquement si déficit fort (`< 17.5°C`), `20.0°C` jusqu'à `18.4°C`, puis croisière douce `19.0°C` (`Shift +3/+4`) pour éviter l'overshoot en soirée.

3. **Plancher Hors-Gel Sécurisé (Indépendant de l'occupation) :**
   - **Seuil absolu :** `8.0°C` (`frost_floor`). Si n'importe quelle pièce descend sous 8°C, la chaudière bascule immédiatement en `forcedNormal`, que la maison soit occupée ou vide.

### B. Hystérésis Dynamique à Deux Seuils (Schmitt Trigger, Deadband 0.4°C)

Pour éliminer les micro-allumages intempestifs et favoriser des macro-cycles continus sans surchauffe, le système applique une hystérésis calibrée à 0.4°C :

```mermaid
stateDiagram-v2
    [*] --> Repos : Température OK
    Repos --> Chauffe : T° mesurée < (Cible - 0.4°C)
    Chauffe --> Chauffe : Chauffe maintenue tant que T° < Cible\n(et min. 15 minutes)
    Chauffe --> Repos : T° mesurée >= Cible ET Durée >= 15 min
```

- **Si la chaudière est à l'arrêt (`dhw`) :**  
  Le besoin de chauffe se déclenche dès que la température mesurée passe sous :  
  $$\text{Seuil de démarrage} = \text{Cible} - 0.4^\circ\text{C}$$  
  *(Exemple : pour une consigne salon de 19.0°C, redémarrage dès 18.6°C).*
- **Si la chaudière est en chauffe (`forcedNormal`) :**  
  Le chauffage est maintenu jusqu'à atteindre la vraie cible complète :  
  $$\text{Seuil d'extinction} = \text{Cible}$$  
  *(Exemple : extinction uniquement à 19.0°C réels).*
- **Garde-fou temporel anti-court-cycle :**  
  Une fois la chauffe démarrée, le système **interdit d'éteindre la chaudière avant 15 minutes continues de fonctionnement** (sauf si tout le monde quitte la maison). Cela permet au brûleur Matrix d'atteindre son palier de modulation stabilisé à basse puissance (17-18%).
- **Anti-rebond au repos (Veille passive cadencée) :** Après extinction (`dhw`), une pause minimale de **45 minutes en journée (08h00 – 00h00)** est respectée pour laisser l'inertie des 30 tonnes de pierre de Jaumont restituer la chaleur. La nuit (00h00 – 08h00), cette pause est raccourcie à **25 minutes** pour préserver la température des combles sous toiture sans inertie lourde.

### C. Synchronisation Dynamique de la Consigne d'Ambiance ViCare
Pour éviter que la régulation interne Vitotronic ne calcule sa courbe sur une fausse cible basse (ex. 17°C) quand le salon demande 19°C, l'automatisation synchronise automatiquement la consigne ambiante de la chaudière ([`climate.vitrocrossal_300_cu3a_heating`](file:///root/config/packages/heating_manager_bedroom.yaml)) :
- **Journée & Soirée (présence) :** `19.0°C` (ou selon besoin salon).
- **Nuit (21h30 – 08h00) :** `17.0°C` (coupure anticipée synchronisée pour valoriser l'inertie de la pierre de Jaumont).
- **Absence :** `16.0°C` (avec palier de maintien court à 18.0°C si < 4h).
Cela garantit que l'eau envoyée dans les radiateurs dispose de la puissance thermique nécessaire pour vaincre l'inertie des murs en pierre sans provoquer de courts-cycles de surchauffe locale.

---

## 5. Gestion de la Vanne Connectée, Puits Thermique & Sécurité Blocage

Dans la chambre, le radiateur est équipé d'une tête thermostatique Zigbee [`climate.thermostat1`](file:///root/config/packages/heating_manager_bedroom.yaml) (2 piles AA / NiMH) et la température de la pièce est mesurée par une sonde murale indépendante `sensor.thermo_1_temperature`.

### Le Problème Résolu (L'Étranglement Thermique) :
La sonde interne d'une tête thermostatique lit $+2$ à $+4^\circ\text{C}$ au-dessus de la pièce près du corps chaud (ex. $20.4^\circ\text{C}$ pour $18.2^\circ\text{C}$ réel). Pilotée sur sa propre sonde, la vanne fermait le clapet avant que la chambre ne soit chaude, provoquant la surchauffe de l'échangeur.

### La Solution Déployée (Actionneur Pur + Puits Thermique Ciblé + Sécurité Piles) :
- **Actionneur pur sur `sensor.thermo_1_temperature` :**
  - Dès qu'une chauffe ou un puits thermique est requis : vanne forcée à **`25.0°C`** (ouverture franche 100 %).
  - Dès que la demande cesse : vanne fermée à **`max(cible - 2.0°C, 12.0°C)`** (ex. `14.0°C` en éco `16.0°C`).
- **Puits thermique modéré (`puits_normal`) & urgence (`puits_urgence`) :**
  - *En journée (`08h00 – 21h30`), quand le salon chauffe (`salon_needs_heat`) :* la chambre sert de léger tampon uniquement jusqu'à **`cible + 1.0°C`** (fermeture à **`+1.4°C`** soit `17.4°C`, sans battement ni surchauffe inutile des combles jusqu'à `18.6°C`).
  - *En urgence anti-court-cycle (`starts_last_hour >= 5` ou statut 🔴) :* `puits_urgence` ouvre la vanne jusqu'à **`18.5°C`** le temps d'absorber la puissance excédentaire.
  - À **`21h30`**, la coupure du salon et l'extinction des puits thermiques sont strictement synchronisées.
- **Surveillance tension piles & verrou anti-gaspillage :**
  - Alerte basée sur la tension **`sensor.thermostat1_voltage < 2350 mV`** (adaptée aux accus NiMH `1.2V`), perte de calibration (`thermostat1_calibrated == 'off'`) ou alarme clapet (`thermostat1_valve_alarm == 'on'`).
  - **Sécurité radiateur bloqué (`securite_detection_radiateur_chambre_bloque`) :** si `binary_sensor.vanne_chambre_anomalie_debit` reste actif **45 min** (vanne commandée à `>= 24°C` mais corps `< 19.2°C` et chambre `< cible - 0.5°C`), `input_boolean.securite_vanne_chambre_bloquee` verrouille la demande chambre pour éviter de chauffer le RDC en boucle, avec **réarmement automatique** dès que le corps chauffe (`> 19.9°C`), que la chambre remonte (`> 16.5°C`) ou que les piles sont remplacées (`battery > 30 %`).

---

## 6. Eau Chaude Sanitaire (ECS) & Anti-Légionelle

### A. Caractéristiques du Ballon Vitocell 100 (200 Litres)
- **Modèle :** Viessmann Vitocell 100 à serpentin hélicoïdal immergé jusqu'au fond de cuve pour un réchauffement homogène de l'ensemble du volume d'eau.
- **Réserve disponible :** 200 Litres d'eau chaude stockée à 50°C fournissent environ **280 à 300 Litres d'eau mitigée à 38°C** (soit 5 à 6 douches consécutives sans aucun besoin de réchauffage en direct).
- **Inertie du stockage :** L'isolation thermique performante (pertes statiques réduites $q_{BS} \approx 1.2\text{ à } 1.4\text{ kWh/24h}$ à 50°C) permet de conserver l'eau chaude pendant plus de 24h sans déperdition critique.

### B. Programmation Horaire Pilotée (`19h00 – 22h00`) & Rattrapage `06h00` Conditionnel
- **Plage de réchauffage unique :** **19h00 à 22h00** tous les jours (`automation.ecs_activation_plage_soir_19h` -> `50°C`, coupure à `10°C` à `22h00` via `automation.ecs_extinction_plage_nuit_jour_23h`).
- **Synergie avec les 200 Litres (douches en soirée) :** Une unique chauffe le soir (`~0,65 h` quand pas de rattrapage) suffit pour les douches du soir et les tirages du lendemain matin/journée.
- **Rattrapage matinal à 06h00 strictement filtré :** `automation.ecs_rattrapage_matinal_de_secours` ne chauffe à `06h00` (`45 min`) **que** si `input_boolean.ecs_rattrapage_matinal_requis` est à `on` (flag posé si la chauffe du soir `19h00` a été sautée ou en retour d'absence), évitant toute relance matinale inutile quand la réserve est déjà chaude.
- **Reste de la journée & Nuit (`22h00 – 19h00`) :** Réchauffage coupé (`10°C`), supprimant les maintiens nocturnes parasites.

### C. Consignes de Température
- **Consigne permanente de base :** **50°C** (`number.vitrocrossal_300_cu3a_dhw_temperature` et `water_heater.vitrocrossal_300_cu3a_domestic_hot_water`).
  - *Avantage :* Réduit les déperditions statiques du ballon de 15% à 20% par rapport à une ancienne consigne à 55°C, tout en délivrant une eau très confortable pour les usages quotidiens (eau mitoyenne à 38-40°C).
- **Boost manuel 1 heure :**  
  Les scripts `hot_water_boost_1h` et `boost_eau_chaude_2_douches` permettent de forcer ponctuellement le ballon à **50°C** pendant 1 heure (en cas de besoin exceptionnel en journée hors de la plage habituelle).  
  - **Verrouillage anti-doublon (19h00 – 22h00) :** Pendant la plage programmée du soir, le boost est automatiquement **désactivé** pour éviter tout conflit ou doublon.  
  - À la fin de la minuterie, la consigne est automatiquement rétablie à sa valeur nominale (ou 10°C si absence prolongée active ou hors plage `19h00–22h00`).

### D. Cycle Anti-Légionelle Hebdomadaire Automatisé
- **Automatisation :** [`automation.cycle_anti_legionelle_hebdomadaire_ecs`](file:///root/config/packages/heating_manager_bedroom.yaml#L418-L450).
- **Déclenchement :** Chaque **dimanche à 19h00** (au démarrage exact de la plage ECS 19h-22h).
- **Action :** Consigne portée à **60°C** pendant 1h30 (jusqu'à 20h30).
- **Désinfection :** Sur un grand volume de 200 Litres, une montée hebdomadaire à 60°C garantit l'élimination totale de tout germe ou bactérie dans l'ensemble de la cuve et du circuit.
- **Retour normal :** À 20h30, la consigne revient automatiquement à **50°C** avec notification sur smartphone.

### E. Absence Physique de Bouclage Sanitaire (`dhw_circulation_pump`)
- **Constat d'installation :** Il n'existe **aucun réseau de bouclage d'eau chaude sanitaire (recirculation) ni circulateur physique** dans la maison.
- **Télémétrie ViCare :** L'entité `binary_sensor.vitrocrossal_300_cu3a_dhw_circulation_pump` correspond au relais interne 28 de la Vitotronic 200 qui commute à vide de 05h40 à 00h12 selon le programme d'usine Viessmann.
- **Directive formelle pour l'Agent IA :** Cette entité ne pilote aucun moteur physique et doit être **strictement ignorée** dans tous les bilans énergétiques, diagnostics de pertes thermiques et audits hebdomadaires.

### F. Économie ECS lors des Week-ends d'Absence
- **Automatisations :** [`automation.ecs_activation_plage_soir_19h`](file:///root/config/packages/heating_manager_bedroom.yaml) et [`automation.ecs_retablissement_au_retour_domicile`](file:///root/config/packages/heating_manager_bedroom.yaml).
- **Principe :** Les vendredis, samedis et dimanches soirs à 19h00, si la maison est vide depuis plus de 4 heures (`zone.home == 0`) et qu'aucun retour n'est prévu ce soir, la chauffe du ballon est automatiquement **sautée** (`input_boolean.ecs_coupure_weekend_absent` actif) pour économiser 9 à 15 kWh de gaz par week-end.
- **Rétablissement automatique :** Dès que Loïc ou Emma rentrent à la maison (`zone.home > 0`) entre 19h00 et 22h00, la consigne remonte immédiatement à 50°C pour assurer l'eau chaude du retour (sinon `input_boolean.ecs_rattrapage_matinal_requis` planifie le rattrapage de 06h00).

---

## 7. Détection d'Aération Sécurisée

Pour éviter de chauffer avec une fenêtre ouverte sans subir de fausses coupures causées par les déperditions rapides de la toiture :

1. **Pente de détection thermique (`binary_sensor.chute_temperature_chambre`) :**
   - Calculé par la plateforme `trend` sur la sonde murale de la chambre.
   - Seuil de gradient : `min_gradient: -0.0050` (soit une chute brutale de **-1.8°C en 6 minutes**). Une simple baisse lente liée au froid extérieur ne déclenche rien.
2. **Interdiction nocturne stricte (21h00 – 08h00) :**
   - Aucune coupure d'aération ne peut être déclenchée la nuit ni pendant le planning de sommeil.
3. **Désactivation de la détection matérielle de la vanne :**
   - `switch.thermostat1_window_detection` est maintenu à `off` en permanence pour empêcher l'algorithme interne imprécis de la tête Zigbee de fermer le radiateur.

---

## 8. Télémétrie, Alertes & Anti-Court-Cycle

Définie dans [`packages/vitrocrossal_telemetry.yaml`](file:///root/config/packages/vitrocrossal_telemetry.yaml) :

- **`sensor.vitrocrossal_statut_cycle` :**
  - 🟢 **Optimal (Cycles longs) :** Durée moyenne $\ge 25\text{ min/cycle}$.
  - 🟡 **Modéré :** Entre $12$ et $25\text{ min/cycle}$.
  - 🔴 **Court-cycle détecté :** Durée moyenne $< 12\text{ min/cycle}$.
- **`sensor.vitrocrossal_allumages_derniere_heure` :**
  - Compte le nombre de démarrages du brûleur sur les 60 dernières minutes.
  - Déclenche [`automation.vitrocrossal_alerte_court_cycle`](file:///config/packages/vitrocrossal_telemetry.yaml#L178-L193) avec notification sur mobile si les allumages dépassent **6 par heure** (filtrage des transitions normales d'ECS et seuil anti-mitraillage).
- **`sensor.vitrocrossal_efficacite_condensation` :**
  - Calcule en temps réel si la chaudière condense à 98% (eau de départ $\le 54^\circ\text{C}$, retour froid $\le 42^\circ\text{C}$), 92% ($\le 60^\circ\text{C}$) ou hors condensation ($> 60^\circ\text{C}$).

### B. Modélisation Énergétique, Gazpar & Télémétrie Brûleur

Définie dans [`packages/gaz_performance.yaml`](file:///root/config/packages/gaz_performance.yaml) :

1. **Courbe physique continue Matrix (kW PCS) :**
   - La puissance instantanée [`sensor.vitrocrossal_puissance_bruleur_live`](file:///root/config/packages/gaz_performance.yaml) suit la modulation réelle du brûleur en Pouvoir Calorifique Supérieur (PCS) :
     $$P(mod) = 4{,}5 + \left(\frac{\max(0, mod - 18)}{82}\right) \times 19{,}1\text{ kW PCS}$$
   - Plancher à $4{,}5\text{ kW}$ pour $mod = 18\text{ \%}$, plafond à $23{,}6\text{ kW}$ pour $mod = 100\text{ \%}$.
   - Bloc `availability:` strict : passage en `unavailable` en cas d'indisponibilité de l'API ViCare pour éviter toute injection de puissance fantôme.

2. **Modélisation journalière calibrée sur GRDF (temps réel & J-1 à J-3) :**
   - Calibrage vérifié des jours doux (`18–21/11`, `6–11 °C` ext., `61–91 kWh` GRDF) jusqu'au gel continu (`23–26/11`, `0,2–1,4 °C` ext., `134–156,5 kWh` GRDF, précision $\approx \pm 1\,\%$ à $2,4\,\%$ sur le `23–26/11`).
   - **Croisière chauffage (`sensor.gaz_kwh_jour_effectif`) :** **$6{,}2\text{ kW PCS}$** par heure de chauffage + **$0{,}25\text{ kWh}$** par allumage brûleur (`starts`) + **$20{,}5\text{ kW PCS}$** par heure de charge ECS :
     $$E_{\text{jour}} = (T_{\text{heat}} \times 6{,}2) + (\text{starts} \times 0{,}25) + (T_{\text{ecs}} \times 20{,}5)\text{ kWh}$$
   - **Veille (`sensor.gaz_kwh_hier`) :** modélisation approximée à $7{,}2\text{ kW}$ chauffage + $20{,}5\text{ kW}$ ECS sur `temps_total_hier` / `temps_ecs_hier`.

3. **Persistance locale du coefficient de conversion PCS ($kWh/m^3$) :**
   - Stocké dans [`input_number.gaz_converter_factor_kwh_m3`](file:///root/config/packages/gaz_performance.yaml) **sans valeur `initial:`**, garantissant la restauration native depuis `.storage/core.restore_state` à chaque redémarrage de Home Assistant.
   - Resynchronisé automatiquement à chaque mise à jour de `sensor.gazpar_card` et au démarrage de Home Assistant via [`automation.gazpar_memorisation_facteur_conversion_pcs`](file:///root/config/packages/gaz_performance.yaml).

4. **Recalage temporel J-1 / J-2 / J-3 et Capteur d'écart Gazpar :**
   - GRDF publie les relevés quotidiens avec 24 à 72 h de décalage.
   - [`sensor.gaz_kwh_j_3`](file:///root/config/packages/gaz_performance.yaml) capture `sensor.gaz_kwh_avant_hier` chaque soir à **23:59:45**, et [`sensor.gaz_kwh_avant_hier`](file:///root/config/packages/gaz_performance.yaml) capture `sensor.gaz_kwh_hier` à **23:59:50** (triggers time purs, restauration native au boot).
   - [`sensor.gaz_officiel_ecart_telemetrie`](file:///root/config/packages/gaz_performance.yaml) compare la valeur Gazpar reçue avec la journée exacte correspondante (J-1, J-2 ou J-3), et passe proprement en `unavailable` au-delà de 72 h de retard.

5. **Découpage géométrique dans l'audit hebdomadaire Hermes :**
   - Dans [`hermes-scripts/heating_weekly_analysis.py`](file:///root/config/hermes-scripts/heating_weekly_analysis.py), `burner_split()` soustrait géométriquement les plages de charge ECS `binary_sensor.vitrocrossal_300_cu3a_dhw_charging` de chaque segment brûleur, sans perturbation par la chaleur résiduelle post-ECS (> 55°C).
   - `heating_energy()` calcule l'énergie chauffage via la courbe continue Matrix.

---

---

## 9. Cartographie des Entités & Fichiers de Configuration

| Composant | Fichier source | Rôle / Description |
| :--- | :--- | :--- |
| **Gestionnaire Chauffage & ECS** | [`packages/heating_manager_bedroom.yaml`](file:///root/config/packages/heating_manager_bedroom.yaml) | Cœur algorithmique : régulation, hystérésis `0.4°C`, actionneur TRV pur + sécurité blocage, absences `< 2h / 2–4h / >= 4h / forcée`, ECS `19h–22h` + anti-légionelle. |
| **Auto-Tuning Loi d'Eau** | [`packages/heating_curve_autotuning.yaml`](file:///root/config/packages/heating_curve_autotuning.yaml) | Pilotage dynamique Shift (`+2` éco, `+3`/`+4` croisière météo-adaptative, `+4`/`+6` boost) et calibration pente grand froid à `20h30`. |
| **Télémétrie & Alertes Chaudière** | [`packages/vitrocrossal_telemetry.yaml`](file:///root/config/packages/vitrocrossal_telemetry.yaml) | Calcul durée moyenne des cycles, allumages/h, efficacité condensation, alerte mobile. |
| **Performance Gaz & Coûts** | [`packages/gaz_performance.yaml`](file:///root/config/packages/gaz_performance.yaml) | Estimation temps réel de la consommation gaz (kWh, m³, €) et intégration Gazpar GRDF. |
| **Dashboard Énergie** | [`maison_energie_dashboard.yaml`](file:///root/config/maison_energie_dashboard.yaml) | Cartes de supervision en direct, métriques brûleur, statuts et contrôles rapides. |

