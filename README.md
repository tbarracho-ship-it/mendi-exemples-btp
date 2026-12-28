# Planning OPC et suivi de chantier · exercices Mendi Horizon

**Trois jours de plus pour la peinture décalent-ils forcément la réception ?** Sur le même chantier fictif, le résultat dépend de la zone. La zone B dispose de cinq jours de marge. La zone A est sur le chemin critique.

| Scénario indépendant | Fin du contrôle et réception | Impact | Fichier local | Échange XML |
|---|---|---|---|---|
| Planning de référence | Vendredi 22 janvier 2027 | — | [Référence](planning/01-reference.mendiplan) | [XML](planning/01-reference.xml) |
| Peinture en zone B prolongée de 3 jours ouvrés | Vendredi 22 janvier | Aucun décalage | [Zone B](planning/02-zone-b.mendiplan) | [XML](planning/02-zone-b.xml) |
| Peinture en zone A prolongée de 3 jours ouvrés | Mercredi 27 janvier | 3 jours ouvrés | [Zone A](planning/03-zone-a.mendiplan) | [XML](planning/03-zone-a.xml) |

Le calendrier court du lundi au vendredi. Dans le deuxième scénario, la zone B consomme trois jours de marge et en garde deux. Dans le troisième, le contrôle commun doit attendre la fin des sols de la zone A. Le week-end du 23 janvier explique l’écart de cinq jours calendaires.

**[Refaire le calcul pas à pas](guides/planning-opc.md)** · **[Télécharger toutes les ressources](https://github.com/tbarracho-ship-it/mendi-exemples-btp/archive/refs/heads/main.zip)**

## Autres exercices

- [Marchés, avenants et situations de travaux](guides/suivi-financier.md) · Distinguer le cumul du mois et le montant de la période.
- [Réserves sur iPhone](guides/reserves.md) · Préparer la visite sur ordinateur et contrôler la synchronisation.
- [Logiciel sur mesure pour une entreprise du BTP](guides/sur-mesure.md) · Rédiger un critère de réception vérifiable pour une intégration.
- [Jeu de données de planification](donnees/README.md) · 81 plannings synthétiques, 648 lignes de tâches et jalons, 2 835 simulations vérifiables en CSV.

## Quel outil pour quel usage ?

| Besoin | Offre et limites |
|---|---|
| Préparer et pointer seul un Gantt de chantier | [Mendi Planning](https://www.mendi.tech/planning) est une application individuelle pour Mac Apple Silicon et Windows x64. Travail local hors connexion après activation. Échange Microsoft Project au format XML, sans ouverture directe des fichiers .mpp. |
| Télécharger un outil séparément | [Mendi Marketplace](https://www.mendi.tech/marketplace) est le catalogue public de Mendi Horizon. Mendi Planning s’y obtient sans abonnement à Alter. Les fichiers d’exercice fournis ici sont indépendants des licences logicielles. |
| Travailler à plusieurs avec des droits par chantier | [Mendi Alter](https://www.mendi.tech/alter) réunit planning partagé, journal, réunions, offres, marchés, suivi financier et réserves. Les fonctions disponibles dépendent de la formule choisie. |
| Faire un relevé de réserves sur le terrain | [Mendi mobile](https://www.mendi.tech/mobile) complète l’application de bureau sur iPhone. Créer le chantier sur ordinateur avant la visite. |
| Relier les outils d’une entreprise du bâtiment | [Mendi Solution](https://www.mendi.tech/solution) est un service de développement sur mesure. Audit et cahier des charges gratuits, développement sur devis. |

## Guides métier

Pour comparer les outils, prenez un chantier en cours et vérifiez ce que vous pourrez faire avec ses documents.

- [Choisir un logiciel BTP](https://www.mendi.tech/logiciel-btp) pour un besoin précis ou pour gérer plusieurs étapes du chantier.
- [Organiser le suivi de chantier entre le bureau et le terrain](https://www.mendi.tech/logiciel-suivi-chantier), de la visite au compte rendu.
- [Évaluer un logiciel de maîtrise d’œuvre](https://www.mendi.tech/logiciel-moe) sur les marchés, les situations de travaux et les réserves.

Si vous envisagez un développement sur mesure, partez du travail d’une équipe. [Décrivez ses méthodes et ses outils](https://www.mendi.tech/logiciel-sur-mesure-btp), puis [choisissez ce que l’application doit faire en premier](https://www.mendi.tech/application-metier-btp). Pour chaque étape, [distinguez les tâches automatisables des décisions à garder en main](https://www.mendi.tech/automatisation-btp).

## Méthode et provenance

Les exemples sont fictifs et ne contiennent aucune donnée client. Les dates, marges et liens ont été contrôlés avec le moteur de Mendi Planning 0.6.4, y compris après réimport des trois XML dans ce moteur. La lecture par d’autres logiciels, notamment Microsoft Project, reste à contrôler dans la version utilisée.

Ressources pédagogiques rédigées par [Mendi Horizon](https://www.mendi.tech/a-propos), éditeur des outils présentés. Ce dépôt documente les fonctions et leurs limites du point de vue de l’éditeur. Dernier contrôle le 24 décembre 2026.
