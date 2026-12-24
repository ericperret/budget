# Finances publiques de la France, 1970-2025

Recettes, dépenses, PIB, déficit et dette, année par année, dans une seule page HTML. Aucun serveur, aucune librairie, aucun lien externe.

## [Voir la page en direct](https://ericperret.github.io/budget/finances_publiques.html)

![Vue générale : recettes, dépenses, structure de la dépense et postes de 2025](copie_generale.png)

## Contenu

- **Deux vues :** l'État seul (depuis 1978) ou toutes les administrations (depuis 1970).
- **Courbes :** recettes, dépenses et PIB, avec les récessions, les présidents et les Premiers ministres.
- **Structure de la dépense :** dépenses courantes, intérêts de la dette, investissement.
- **Dépenses et recettes par poste :** un clic sur une année, puis sur un poste, ouvre le détail.
- **Infobulles :** explication, montant exact, document source, numéro de tableau ou page.
- **À qui l'État verse :** institutions, opérateurs et collectivités, nom par nom, en 2025.
- **Plus de 1 Md€ :** liste des plus gros postes, avec recherche, et onglet Fourre-tout pour ce qui n'est pas détaillé.
- **Budget exécuté 2025 :** les 125 programmes du budget général et leurs catégories.
- **Sécurité sociale :** produits, charges et résultat des cinq branches, en 2024 et 2025.
- **Dossiers :** associations subventionnées, 459 dépenses fiscales, engagements futurs de l'État, hôpitaux, marchés sans mise en concurrence, exonérations, enseignement supérieur, logement, culture et recherche appliquée.
- **Todo list :** points ouverts, rangés par priorité.

## Les retraites par décile

Pension nette par mois, pour une personne seule, après prélèvements sociaux et impôt sur le revenu. Chemin : Toutes administrations, 10 - Protection sociale, 10.2 - Vieillesse.

![Retraites par décile, répartition actuelle](copie_retraites_deciles.png)

Les boutons Linéaire, Convexe et Optimum simulent une autre répartition, à enveloppe constante.

## Méthode

- **Pas de double compte :** les cotisations imputées et la production pour emploi final propre sont retirées des dépenses et des recettes.
- **Crédits d'impôt en brut :** l'impôt entier est en recette, le crédit d'impôt restituable en dépense, comme dans les tableaux de l'Insee.
- **Intitulés :** repris des tableaux officiels. La mention « calcul » signale une ligne obtenue par différence.
- **Estimations :** par fonction, les écritures retirées sont réparties au prorata. L'impôt sur les pensions est calculé au barème des revenus 2020 (une part, plus de 65 ans, aucun autre revenu).
- **Écarts :** quand deux sources officielles ne donnent pas le même montant, la différence est affichée.
- **Années récentes :** 2024 est semi-définitif, 2025 provisoire.

## Sources

- Insee, comptes nationaux annuels, base 2020
- DREES, comptes de la protection sociale, comptes de la santé, échantillon interrégimes de retraités 2020
- Compte général de l'État 2025, rapports annuels de performances 2025
- Projet de loi relatif aux résultats de la gestion 2025, annexes 1 et 2
- Commission des comptes de la Sécurité sociale, rapport d'octobre 2026
- Agirc-Arrco, chiffres clés 2024 et 2025 ; Unédic, rapport financier 2025
- Annexe « Opérateurs de l'État » au projet de loi de finances 2027

## Utilisation

Ouvrir `finances_publiques.html` dans un navigateur. La page fonctionne aussi hors ligne.

## Licence

Utilisation libre et non commerciale, avec mention de la source et de l'auteur. Usage commercial interdit sans autorisation de l'auteur par mail.

Eric PERRET, version 9.6, 24/12/2026
