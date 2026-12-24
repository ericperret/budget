# Finances publiques de la France, 1970-2025

Recettes, dépenses, PIB, déficit et dette, année par année, dans une seule page HTML. Aucun serveur, aucune librairie. Seuls liens externes : les PDF des comptes au Journal officiel.

## [Voir la page en direct](https://ericperret.github.io/budget/finances_publiques.html)

![Vue générale : recettes, dépenses, structure de la dépense et postes de 2025](copie_generale.png)

## Contenu

- **Deux vues :** l'État seul (depuis 1978) ou toutes les administrations (depuis 1970).
- **Courbes :** recettes, dépenses et PIB, avec les récessions, les présidents et les Premiers ministres.
- **Structure de la dépense :** dépenses courantes, intérêts de la dette, investissement.
- **Dépenses et recettes par poste :** un clic sur une année, puis sur un poste, ouvre le détail.
- **Infobulles :** explication, montant exact, document source, numéro de tableau ou page.
- **Détail jusqu'au bénéficiaire :** hôpitaux compte par compte, hébergement et culture jusqu'au nom des associations, universités et écoles, recherche appliquée.
- **Le même argent, vu autrement :** carte en rectangles en bas de page. Douze vues : programmes, opérateurs et collectivités, associations, niches fiscales, exonérations, Sécurité sociale, hôpitaux, autres transferts, marchés sans concurrence, engagements futurs, postes de plus de 1 Md€, tableau par année.
- **Carte ou liste :** un bouton bascule la vue en liste complète, triable par nom ou par montant. Ctrl+clic sur un rectangle ouvre sa liste. Le rectangle « N autres » ouvre celle des postes trop petits pour être dessinés.
- **Associations de Guyane :** un rectangle par association, ses versements dedans en pointillés. Classement par association, programme, commune, adresse, comptes publiés ou versement, filtre sur le nom ou la rue.
- **Recherche :** un seul champ pour toutes les vues, avec le nombre de résultats sur chaque bouton.
- **Couleurs fixes :** un poste garde la même couleur quels que soient l'année, le périmètre et la vue ; la carte reprend les couleurs des fonctions. Montants négatifs en zébré.
- **Méthode et sources :** bouton en pied de page.

## Les retraites par décile

Pension nette par mois, pour une personne seule, après prélèvements sociaux et impôt sur le revenu. Chemin : Toutes administrations, 10 - Protection sociale, 10.2 - Vieillesse.

![Retraites par décile, répartition actuelle](copie_retraites_deciles.png)

Les boutons Linéaire, Convexe et Optimum simulent une autre répartition, à enveloppe constante.

## Méthode

- **Pas de double compte :** les cotisations imputées et la production pour emploi final propre sont retirées des dépenses et des recettes.
- **Crédits d'impôt en brut :** l'impôt entier est en recette, le crédit d'impôt restituable en dépense, comme dans les tableaux de l'Insee.
- **Intitulés :** repris des tableaux officiels. La mention « calcul » signale une ligne obtenue par différence.
- **Estimations :** par fonction, les écritures retirées sont réparties au prorata. L'impôt sur les pensions est calculé au barème des revenus 2020 (une part, plus de 65 ans, aucun autre revenu).
- **Montants précédés de « ≈ » :** montant de l'Insee réparti selon un autre document officiel, nommé dans l'infobulle.
- **Écarts :** quand deux sources officielles ne donnent pas le même montant, la différence est affichée.
- **Années récentes :** 2024 est semi-définitif, 2025 provisoire.

## Couleurs

![Légende des couleurs](couleurs.svg)

- Un poste garde la même couleur quels que soient l'année, le périmètre et la vue.
- Aux niveaux suivants, il garde la couleur de son parent, du ton le plus fort au plus clair.
- Zébré, couleur du parent et blanc : montant négatif, ou association de Guyane sans comptes trouvés.
- Cerclé d'or : association qui dépose les comptes de ses activités en Guyane.
- Dans la carte, une mission prend la couleur de la fonction la plus proche. C'est un repère, sans effet sur les montants.

## Sources

- Insee, comptes nationaux annuels, base 2020
- DREES, comptes de la protection sociale, comptes de la santé, échantillon interrégimes de retraités 2020
- Compte général de l'État 2025, rapports annuels de performances 2025
- Projet de loi relatif aux résultats de la gestion 2025, annexes 1 et 2
- Commission des comptes de la Sécurité sociale, rapport d'octobre 2026
- Agirc-Arrco, chiffres clés 2024 et 2025 ; Unédic, rapport financier 2025
- Annexes « Opérateurs de l'État » et associations subventionnées au projet de loi de finances 2027
- IGF-IGAS, rapport sur les hôpitaux publics, 2025
- Adresses des associations de Guyane : Répertoire national des associations (RNA), ministère de l'Intérieur, données ouvertes publiées sur data.gouv.fr (https://www.data.gouv.fr/datasets/repertoire-national-des-associations), fichier `rna_waldec_20261001_dpt_973.csv` du 1er octobre 2026. Aucune autre source n'est utilisée pour les adresses.
- Comptes annuels des associations de Guyane : Journal officiel des associations, données ouvertes de la DILA (jeu `jo_associations`), recherche par numéro SIREN le 24/12/2026 pour les 46 associations qui ont reçu plus de 153 000 € de l'État en 2025. Les PDF déposés s'ouvrent depuis la page, sur journal-officiel.gouv.fr. Associations sans comptes trouvés : zébrées. Cerclées d'or et listées sous la carte : les 17 qui déposent les comptes de leurs activités en Guyane. Non cerclées : comptes de la maison mère sans détail Guyane (Croix-Rouge française, Sud Formation) et comptes non trouvés, dont deux dépôts sans aucun compte (Yenkumu Lutu, SEPANGUY). Au clic : produits, charges, résultat, subventions, dons, salaires, primes, effectif, disponibilités, dettes, recopiés du dernier PDF avec les pages.
- Argent de l'étranger : dernier dépôt de 17 associations de Guyane (exercices clos en 2023 et après), cherché le 24/12/2026. État publié : 1 (Croix-Rouge française, 24 997 596 € en 2025, note 26, page 38, toute l'association). Aucun état trouvé : 13. Déposé sans annexe : 3.

## Todo list

### Page

- [x] **Associations, vue Guyane :** un rectangle par association, ses versements en sous-carrés pointillés ; classement par programme, par commune ou par association ; filtre sur le nom. *Fait, version 10.3.*
- [x] **Associations, adresses :** adresse du siège et classement par adresse. *Fait, version 10.4 : 391 adresses sur 489.*
- [x] **Associations, comptes :** signaler celles dont les comptes sont publiés au Journal officiel. *Fait, version 10.7 : 19 associations avec comptes, 27 sans, sur 46 (corrigé en 10.11).*

### Chiffres

Montants 2025, toutes administrations sauf mention contraire.

### Priorité 1 : argent sans destinataire clair

- [ ] **Autres transferts courants de l’État, économie et emploi (04.1)** (13,9 Md€) : Au moins 12,3 Md€ vont à d’autres administrations. Les exonérations remboursées à la Sécurité sociale (vue Exonérations) font 8,1 Md€ au plus : elles n’expliquent pas tout. Reste à trouver la suite, dont France compétences et France Travail. *3 recherches sur 5.*
- [ ] **Autres transferts courants de l’État, 10 autres lignes** (7,9 Md€) : Sur 31,7 Md€, au moins 20,1 vont à d’autres administrations (vue Autres transferts) et 3,7 à l’hébergement (vue Autres transferts). Culture et recherche appliquée : en partie identifiées (vue Autres transferts). Restent surtout les services annexes à l’enseignement (1,3) et le sport (1,1). *4 recherches sur 5.*
- [ ] **Transferts divers reçus (D75)** (17,6 Md€) : De qui vient cet argent, et à quel titre ? *Pas commencé.*
- [ ] **Associations : versements sans objet indiqué** (5,4 Md€) : Liste 2025 intégrée (vue Associations). Reste à retrouver l’objet dans les conventions des ministères. *Commencé.*
- [ ] **Associations : part non identifiée par la DREES** (14,5 Md€) : L’État a versé 11,8 Md€ aux associations en 2023, 10,5 en 2025. Quelle part vient des collectivités et de la Sécurité sociale ? *Commencé.*
- [ ] **Transferts en capital de l’État, économie et emploi (04.1)** (11,7 Md€) : Le crédit d’impôt recherche (7,3) en fait peut-être partie. À vérifier auprès de l’Insee. *Hypothèse.*
- [ ] **Transferts divers versés (D759)** (10,5 Md€) : Qui reçoit, et à quel titre ? *Pas commencé.*
- [ ] **Avantages fiscaux sans bénéficiaires connus** (28,0 Md€) : 180 avantages sur 459 dont l’État ne donne pas le nombre de bénéficiaires, et 56 dont il ne chiffre pas le coût. *Vue Niches fiscales.*

### Priorité 2 : détail qui manque pour choisir où agir

- [ ] **Hôpitaux : primes régulières et services extérieurs** (4,8 Md€ de services extérieurs) : Comptes détaillés obtenus pour 2023 (vue Hôpitaux). Restent les primes à l’intérieur des salaires, et le contenu des comptes 61 et 62 : nettoyage, informatique, honoraires, assurances. *Rapport IGF-IGAS exploité.*
- [ ] **Crédits d’impôt : part versée, part déduite** (20,2 Md€) : 33 crédits chiffrés, 19,5 Md€. Manque la part réellement remboursée au contribuable, au lieu d’être déduite. *Document lu en entier.*
- [ ] **Marchés publics sans mise en concurrence** (42 279 marchés) : Croiser avec les seuils légaux : beaucoup sont réguliers (fournisseur unique, petit montant, urgence). Isoler ceux qui se répètent. *6 recherches sur 8.*
- [ ] **Cotisations des employeurs par branche** (304,9 Md€) : Aucun document trouvé qui croise employeurs et branches. *En attente.*

### Priorité 3 : chiffres à vérifier

- [ ] **Cotisations Agirc-Arrco** (99,3 Md€) : Ce montant contient-il la compensation des allègements, payée par de l’argent public ? *Pas commencé.*
- [ ] **Impôt sur le revenu : écart Insee et budget** (−15,9 Md€) : Les remboursements aux contribuables expliquent-ils toute la différence ? *Pas commencé.*
- [ ] **Service public de l’énergie** (9,5 ou 7,2 Md€) : Deux documents de l’État, deux montants pour 2025. *Pas commencé.*
- [ ] **Aide médicale de l’État, vue État** (1,4 Md€) : Dans quelle ligne de l’Insee est le reste ? *Pas commencé.*

## Cas d'école

Pour apprendre à lire un dossier de subvention : [Observatoire guyanais de la fonte des glaciers](https://ericperret.github.io/budget/ogfg_site.html), **association fictive**. Douze mécanismes, la question à poser et la pièce à demander pour chacun. Aucun chiffre de l'étude n'en provient.

## Utilisation

Ouvrir `finances_publiques.html` dans un navigateur. La page fonctionne aussi hors ligne.

## Licence

Utilisation libre et non commerciale, avec mention de la source et de l'auteur. Usage commercial interdit sans autorisation de l'auteur par mail.

Eric PERRET, version 10.12, 24/12/2026
