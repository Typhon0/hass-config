# 📊 Rapport Hebdomadaire Chauffage — Semaine 47 (09 au 16 novembre 2026)

## 🏆 Score de Performance Globale : 74 / 100
> Performance correcte avec des leviers d'optimisation clairs, notamment sur le cyclage brûleur et l'intensité énergétique.

## 📈 Métriques Clés
| Indicateur | Valeur | Cible | Statut |
|---|---|---|---|
| Intensité énergétique | 7,34 kWh/DJU | < 4,5 | 🔴 |
| Condensation (chauffage) | 100 % | ≥ 90 % | 🟢 |
| Part ECS du temps brûleur | 15,6 % | 25-30 % | 🟢 |
| Cycles courts (< 10 min) | 407 | 0 | 🔴 |
| Durée moyenne cycle | 7,1 min | ≥ 20 min | 🔴 |
| Écart consigne (chambre / salon) | 0,09 °C / 0,46 °C | ≤ 0,5 °C | 🟢 / 🟢 |

## 🔍 Analyse & Corrélations
- **Comportement thermique & inertie** : Murs en pierre de Jaumont (40-50 cm) = forte inertie thermique. L'intensité hebdomadaire de 7,34 kWh/DJU s'améliore de 11,9 % vs la semaine précédente (8,33), mais reste au-dessus du seuil de vigilance (> 6,0). Les journées complètes varient de 5,03 kWh/DJU (13 nov, meilleur) à 10,74 (11 nov). Les 9 et 16 nov sont marquées incomplètes et exclues des calculs.
- **Qualité de la condensation** : 100 % des marches de brûleur en chauffage sont en condensation (T° de départ ≤ 50 °C) — excellent, la loi d'eau 1.1 est bien réglée pour le CH. Le taux global (88,5 %, ECS incluse) est plus faible car l'ECS à 50 °C requiert une température de départ plus élevée.
- **Cycles brûleur & usure** : 407 cycles courts sur 478 totaux (85 %), dont 332 très courts. Durée moyenne de 7,1 min, bien sous la cible de 20 min. Ce cyclage fréquent provoque une usure prématurée du brûleur et réduit l'efficacité saisonnière.
- **Production ECS** : Part ECS de 15,6 % du temps brûleur (8,9 h), en dessous du seuil de 25-30 % — pas de surchauffe du ballon 200 L. Programmation ECS 19h-23h à 50 °C + anti-légionelle dimanche respectée.
- **Absences** : 15,7 h d'absence sur 6 spans, température mini 15,2 °C (pas de gel). Cependant, le brûleur a fonctionné pendant l'absence (heat_mode_while_away_hours = 8,0 h) — le chauffage n'est pas coupé en absence, ce qui représente un gaspillage évitable.

## 🎯 Top 3 Actions d'Optimisation
1. **[Priorité haute]** : Réduire le cyclage court — augmenter l'hystérésis de 0,5 °C à ≥ 1,0 °C et/ou ajouter un temps minimum d'arrêt entre deux démarrages. Passer de 407 à < 50 cycles courts/semaine. Impact : durée de vie du brûleur, efficacité énergétique.
2. **[Priorité moyenne]** : Corriger l'écart consigne salon (0,46 °C) — affiner la loi d'eau ou vérifier le positionnement de la sonde température salon. Impact : confort thermique, score de performance.
3. **[Priorité basse / observation]** : Vérifier le mode absence — le chauffage a tourné 8 h pendant 15,7 h d'absence. S'assurer que l'absence coupe le chauffage hors hors-gel (8 °C). Impact : économies de gaz.

## ⚠️ Lacunes de Données
aucune