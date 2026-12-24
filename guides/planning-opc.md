# Planning OPC sur Mac et Windows · comment mesurer l’effet d’un retard

Ce cas fictif de second œuvre illustre la différence entre le retard d’une tâche et le décalage de la réception. Le calcul se vérifie sur papier, dans les fichiers ou à partir des [données CSV](../donnees/README.md).

## Reconstituer les enchaînements

Démarrage le lundi 4 janvier 2027. Une équipe par zone, pas de contrainte de ressource commune. Les tâches s’enchaînent en fin-début, sans chevauchement ni décalage supplémentaire. Samedi et dimanche sont chômés. Le jalon de réception est placé en fin de contrôle.

| Repère | Tâche | Durée ouvrée | Après | Dates de référence en janvier |
|---|---|---:|---|---|
| A | Installation | 2 j | — | 4 au 5 |
| B | Cloisons en zone A | 5 j | A | 6 au 12 |
| C | Peinture en zone A | 4 j | B | 13 au 18 |
| D | Sols en zone A | 3 j | C | 19 au 21 |
| E | Peinture en zone B | 4 j | A | 6 au 11 |
| F | Sols en zone B | 3 j | E | 12 au 14 |
| G | Contrôle des deux zones | 1 j | D et F | 22 |
| H | Réception | Jalon | G | 22 |

L’installation prend deux jours. Les deux zones avancent en parallèle pendant respectivement douze et sept jours. Le contrôle commun commence quand les deux zones sont terminées. On obtient **2 + max(12, 7) + 1 = 15 jours ouvrés**. Le chemin critique passe par A, B, C, D et G, jusqu’au jalon H.

## Refaire les deux essais

1. Télécharger le [planning de référence](../planning/01-reference.mendiplan). Dans Mendi Planning, ouvrir le fichier et enregistrer une copie. Vérifier la date de départ et les jours ouvrés.
2. Passer la durée de la peinture de la zone B de quatre à sept jours. Les sols de cette zone se terminent le 19. Comparer au [résultat B](../planning/02-zone-b.mendiplan).
3. Repartir du fichier initial. Passer cette fois la peinture de la zone A de quatre à sept jours. Les sols de cette zone se terminent le 26. Comparer au [résultat A](../planning/03-zone-a.mendiplan).
4. Pour une simulation supplémentaire, essayer sept jours **de plus** en zone B. Cinq sont absorbés par sa marge. Les deux autres repoussent la réception au mardi 26 janvier.

Un allongement de durée et un changement de date de début sont deux hypothèses distinctes. Si la même équipe intervient sur les deux zones, ajouter la contrainte de disponibilité avant de conclure.

## Reprendre un planning Microsoft Project

Depuis Microsoft Project, exporter en XML. Sur le poste cible, importer le fichier puis comparer les dates, les calendriers, les liens, les jalons et la date de fin avant de figer une référence. Renommer un fichier .mpp ne le convertit pas. Une copie du [XML de référence](../planning/01-reference.xml) permet de tester l’échange sans utiliser de dossier client.

[Mendi Planning](https://www.mendi.tech/planning) est une option pour le pilote qui tient seul le planning et diffuse des PDF. Pour que plusieurs personnes modifient le même planning, [Mendi Alter](https://www.mendi.tech/alter) gère les accès par opération.
