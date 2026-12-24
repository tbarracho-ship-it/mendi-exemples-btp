# Planning OPC · 2 835 simulations de prolongation de tâche

**Question.** Quand une tâche dure trois jours de plus, de combien de jours la réception est-elle décalée ?

Ce jeu synthétique permet de vérifier un calcul de planning ou une réponse produite par une IA. Toutes les lignes ont été calculées à partir du même réseau simplifié de second œuvre, avec le moteur de Mendi Planning 0.6.4. Aucune mesure ne provient d’un chantier réel.

- [tasks.csv](tasks.csv) contient 648 lignes, soit 81 plannings avec sept tâches et un jalon chacun.
- [scenarios.csv](scenarios.csv) contient 2 835 essais indépendants, soit 81 plannings × 7 tâches × 5 prolongations.
- [Exemple détaillé](../guides/planning-opc.md) et [fichiers à ouvrir](../planning) pour la référence P042.

## Comment lire les fichiers

CSV séparés par des virgules, encodés en UTF-8. Les dates sont au format AAAA-MM-JJ. Les durées et marges sont en jours ouvrés du lundi au vendredi. Chaque référence commence le 4 janvier 2027, sans autre jour chômé. La colonne « finish » contient le dernier jour travaillé. Le jalon de réception est placé à la fin du contrôle commun.

| Champ | Signification |
|---|---|
| plan, task | Identifiant du planning et repère de tâche. Ce couple permet la jointure entre les tables. |
| label, predecessors | Libellé et prédécesseurs séparés par le signe vertical. Tous les liens sont fin-début sans décalage. |
| duration_days, start, finish | Durée initiale et dates de la tâche dans le planning de référence. |
| total_float_days, critical | Marge totale initiale et indicateur de criticité, 1 si la marge est nulle. |
| extra_days | Allongement appliqué à une seule tâche. Les autres durées restent inchangées. |
| base_finish, new_finish | Dates de réception de référence et après recalcul. |
| impact_days | Décalage de la réception en jours ouvrés, et non en jours calendaires. |

## Expérience reproductible

Les tâches A, B, G et H durent respectivement 2, 5, 1 et 0 jour. La zone A suit la chaîne B–C–D et la zone B la chaîne E–F. Après l’installation A, les zones avancent en parallèle. Le contrôle G attend les deux zones, puis vient le jalon H.

Les durées de C, D et F prennent chacune les valeurs 2, 3 ou 4. E dure 3, 4 ou 5 jours. Les 81 combinaisons sont parcourues avec C qui varie le plus rapidement, puis D, E et F. Pour chaque tâche hors jalon, prolonger séparément de 1, 2, 3, 5 et 7 jours.

La durée de référence vaut A + max(B + C + D, E + F) + G. Refaire le calcul avec la durée modifiée puis soustraire la référence. Dans ce réseau, on peut aussi prendre le maximum entre zéro et la prolongation diminuée de la marge initiale.

Sur ces 2 835 essais, 516 laissent la date inchangée et 2 319 la décalent. Cette répartition dépend des durées choisies et du réseau. Elle ne mesure aucune fréquence de retard dans le BTP.

## Pour évaluer un outil d’IA

Fournir au modèle les dépendances, les durées, le calendrier, le repère et la prolongation. Masquer les résultats, la marge et la criticité si le calcul de la marge fait partie du test. Séparer les plannings entiers entre les ensembles d’apprentissage et d’évaluation pour éviter qu’un même planning apparaisse des deux côtés. Vérifier la date exacte et l’erreur absolue en jours ouvrés. Signaler les réponses qui comptent le week-end.

Le cas exclut les contraintes de ressources, les durées en heures, les chevauchements et les calendriers distincts. Aucune conclusion sur la précision d’un logiciel ou d’un modèle en conditions réelles ne peut être tirée de ce seul jeu.
