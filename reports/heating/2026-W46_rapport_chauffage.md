# 📊 Rapport Hebdomadaire Chauffage — Semaine 46 (2 novembre au 8 novembre 2026)

## 🏆 Score de Performance Globale : 65 / 100
> Score moyen, en repli : condensation parfaite en chauffage, mais l'ECS accapare 55,4 % du brûleur et les cycles courts restent très excessifs.

## 📈 Métriques Clés
| Indicateur | Valeur | Cible | Statut |
|---|---|---|---|
| Intensité énergétique | 7,57 kWh/DJU | < 4,5 | 🔴 |
| Condensation (chauffage) | 100 % | ≥ 90 % | 🟢 |
| Part ECS du temps brûleur | 55,4 % | 25-30 % | 🔴 |
| Cycles courts (< 10 min) | 361 | 0 | 🔴 |
| Durée moyenne cycle | 7,5 min | ≥ 20 min | 🔴 |
| Écart consigne (chambre / salon) | 0,23 °C / 0,75 °C | ≤ 0,5 °C | 🔴 |

## 🔍 Analyse & Corrélations
- **Comportement thermique & inertie** : l'intensité énergétique recule de 16,3 % vs la semaine précédente (9,05 → 7,57 kWh/DJU), mais elle reste au-dessus du repère "surveiller" (> 6) et loin de la cible < 4,5. L'intensité varie de 5,55 (04/11) à 8,58 kWh/DJU (05/11) avec des DJU stables (10,4–12,7), ce qui pointe davantage vers la gestion des charges qu'à la météo. Les murs en pierre de Jaumont 40–50 cm tamponnent bien : chambre à 0,23 °C de la consigne, salon à 0,75 °C (déséquilibre de distribution, pas de manque de puissance).
- **Qualité de la condensation** : 100 % des marches de brûleur chauffage avec départ ≤ 50 °C → excellent, la loi d'eau 1.1 est bien calée pour le chauffage. Côté ECS : seulement 60,9 %, ce qui tire le bilan global à 78,3 % (au-dessous du repère 80–90 %). L'ECS à 50 °C et l'anti-légionelle à 60 °C (dimanche 19h–20h30) sont les causes.
- **Cycles brûleur & usure** : 421 cycles dont 361 < 10 min (85,7 %) et 279 < 5 min ; moyenne 7,5 min (cible ≥ 20 min), soit ~60 cycles/jour. Cause probable : petites demandes ECS répétées + hystérésis 0,5 °C sur un circuit à faible charge. Forte usure et pertes de mise en régime à corriger.
- **Production ECS** : 29,0 h de brûleur pour le chauffage ECS vs 23,4 h pour le chauffage — la part ECS (55,4 %) est quasi le double de la cible (25–30 %) pour un ballon 200 L à 50 °C. 64,1 h en mode ECS au total. Suspect : pertes en veille du ballon, recirculation, ou charges trop fréquentes/courtes.
- **Absences** : 3 absences, 8,9 h cumulées (courtes). Température min 14,4 °C, aucun événement de gel, plancher 8 °C respecté. Le brûleur a tourné 3,7 h en mode chauffage pendant ces plages (pas de coupure intempestive), mais le 14,4 °C montre que la consigne d'absence 16 °C n'est pas pleinement atteinte ou que l'absence a démarré en maison fraîche — inertie suffisante pour des absences courtes, à surveiller.

## 🎯 Top 3 Actions d'Optimisation
1. **[Priorité haute]** : réduire la part ECS du brûleur de 55,4 % vers 25–30 % — vérifier la charge du ballon 200 L (sonde ECS, mitigeur, recirculation, pertes en veille) et baisser la consigne ECS de 50 à 48 °C hors anti-légionelle. Impact : ~13 h de brûleur/semaine libérées, moins de cycles courts, condensation globale remontant de 78,3 % vers > 85 %.
2. **[Priorité moyenne]** : allonger les cycles du brûleur (moyenne 7,5 min, 361 cycles < 10 min) — passer l'hystérésis de 0,5 à 1,0 °C, ajouter une temporisation anti-cyclage de 5–10 min et vérifier la modulation minimale. Impact : viser ≥ 15–20 min par cycle, moins d'usure et de pertes de mise en régime.
3. **[Priorité basse / observation]** : corriger l'écart consigne au salon (0,75 °C > 0,6 °C) — équilibrer les circuits/émetteurs et vérifier la sonde/thermostat du salon ; l'intensité baisse déjà de 16,3 %, poursuivre le suivi avant tout nouvel ajustement de la loi d'eau 1.1.

## ⚠️ Lacunes de Données
Aucune lacune de collecte (`data_gaps` vide). Journées partielles exclues des calculs : 02/11 (début de fenêtre) et 09/11 (jour en cours) — ce ne sont pas des anomalies.
