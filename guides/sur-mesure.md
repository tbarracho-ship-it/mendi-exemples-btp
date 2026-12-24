# Logiciel sur mesure BTP · décrire une intégration avant de la chiffrer

Une entreprise veut rapprocher ses livraisons des factures. Le test suivant sert à préciser une demande. Il s’agit d’un cas fictif, sans déploiement client associé.

## Définir les pièces et la décision attendue

- Commande C07 de 100 unités à 8 € HT.
- Bon BL1 de 60 unités et bon BL2 de 35 unités.
- Facture F01 pour la totalité de la commande au prix convenu.

La quantité justifiée est de 95 unités. Le contrôle doit signaler les cinq unités d’écart, soit 40 € HT, et donner accès aux deux bons. Le responsable doit pouvoir expliquer l’écart et décider de la suite.

| Essai | Résultat attendu |
|---|---|
| Importer deux fois le BL1 | La quantité livrée reste à 95. |
| Recevoir un troisième bon de 5 unités | La quantité atteint 100 et l’écart de quantité disparaît. |
| Saisir un tarif de 8,20 € après réception des 100 unités | Un écart de prix de 20 € apparaît. |
| Supprimer le numéro de commande de la facture | Le rapprochement reste à vérifier par une personne. |

## Questions pour le cahier des charges

Qui valide la livraison ? Quelle pièce fait foi en cas de désaccord ? Les fournisseurs réutilisent-ils les mêmes numéros de bons ? Quels exports ou interfaces sont accessibles dans le logiciel de facturation ? Que doit-il se passer quand un justificatif arrive après la validation ?

Une règle de calcul suffit pour les écarts. Une aide à la lecture peut être étudiée si les bons arrivent sous forme de photos. Prévoir dès le départ le traitement des références ambiguës et des lectures erronées.

[Mendi Solution](https://www.mendi.tech/solution) propose un audit et un cahier des charges gratuits. Le client reçoit une maquette et un devis avant de décider s’il souhaite engager le développement. [Réserver un échange](https://calendar.app.google/uUuoPtFHXSndZhsi7).
