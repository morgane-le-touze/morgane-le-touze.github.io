---
title: "De l’audit au parcours de réservation : refonte du site d’une entreprise de nettoyage automobile écologique"
chapo: "Comment transformer un site vitrine sans réservation en ligne en un véritable parcours de conversion, pour des particuliers comme pour des professionnels ?"
etiquette: Audit UX · Conception
periode: "2025"
titre_court: "De l’audit au parcours de réservation : nettoyage automobile écologique"
ordre: 3
vignette: /assets/images/projet-nettoyage-auto/accueil-hero.jpg
---

> **Le projet en bref**
>
> - **Cadre** : projet académique réalisé pour le titre RNCP Chef de projet digital (Digital Campus, 2025). Agence et commande fictives, entreprise réelle anonymisée.
> - **Client** : une entreprise française de nettoyage automobile écologique, sans eau, intervenant à domicile ou sur le lieu de travail dans plusieurs villes françaises.
> - **Mon rôle** : projet individuel, de l’audit à la maquette testée
> - **Méthodes** : audit UX/UI, SEO et accessibilité, benchmark concurrentiel, empathy maps, personas, user journeys, maquette Figma, tests utilisateurs (guerrilla testing), pré-recettage.
> - **Outils** : PageSpeed Insights, Lighthouse, WCAG Contrast Checker, Stark, SEMrush, Figma.

## Le point de départ

Le site existant reposait sur Wix et présentait une particularité : une page quasiment identique pour chaque ville desservie. Aucune réservation en ligne n’était possible : les rendez-vous se prenaient uniquement par téléphone ou par e-mail.

La question posée au projet : **comment améliorer la présence digitale de l’entreprise pour accompagner son développement, en renforçant son positionnement écoresponsable, sa visibilité locale et la performance de son site ?**

## L’audit de l’existant

L’audit a croisé l’ergonomie, le référencement, la performance et l’accessibilité.

**Ce qui fonctionnait** : une proposition de valeur claire sur chaque page, des témoignages clients rassurants et des coordonnées de contact bien visibles.

**Ce qui freinait l’utilisateur** :

- **Une navigation organisée par villes** plutôt que par besoins : dès l’accueil, une longue liste de localités, sans menu « Services », « Tarifs » ou « Contact ».
- **Aucun parcours de conversion** : le seul appel à l’action était un bouton « Demander un devis » ou un numéro de téléphone.
- **Une structure de titres incohérente** : pages sans H1, titres H6 utilisés pour la mise en forme, ce qui pénalise à la fois le référencement et les lecteurs d’écran.
- **Des contenus dupliqués d’une ville à l’autre**, assimilables à des *doorway pages* pour Google.
- **Des performances mobiles faibles** : 62/100 sur PageSpeed Insights, avec un LCP de 12 secondes.
- **Des contrastes très insuffisants**, certains inférieurs à 2:1, loin du seuil de 4,5:1 exigé par le niveau AA des WCAG.

## Comprendre les utilisateurs

Le site devait convaincre deux publics aux attentes différentes :

- **les particuliers**, actifs et pressés, qui cherchent un service pratique, une tarification claire et une démarche écologique ;
- **les professionnels** pour qui le véhicule est un outil de travail (VTC, artisans, agents immobiliers), qui attendent rapidité, fiabilité et une facture.

Deux empathy maps, puis deux personas, ont permis de traduire ces attentes. Chaque persona correspond aussi à une étape du tunnel de conversion : l’une découvre la marque par une recherche Google, l’autre est déjà prête à réserver.

## Une nouvelle identité visuelle

La refonte s’est accompagnée d’une nouvelle charte graphique. L’identité d’origine, en bleu, bleu foncé et orange, avec des polices système comme Arial et Helvetica, ne traduisait ni l’engagement écologique de l’entreprise ni sa promesse de nettoyage sans eau.

J’ai conçu un nouveau logo qui réunit une feuille stylisée et une voiture dans un même tracé. La courbe inférieure dessine aussi un sourire discret, pour évoquer la satisfaction client et la douceur du geste écologique.

![Le nouveau pictogramme : une feuille et une voiture réunies dans un même tracé](/assets/images/projet-nettoyage-auto/identite-logo.jpg)

La palette repose sur un bleu vert (#3A9D8F) et un beige (#E9E4D4), complétés par un blanc cassé et un noir pour garantir la lisibilité sur tous les supports. Côté typographie, Poppins sert aux titres et au texte courant, et Raleway aux usages éditoriaux et imprimés.

![Palette de couleurs de la charte graphique](/assets/images/projet-nettoyage-auto/identite-couleurs.jpg)
![Typographies de la charte graphique : Poppins et Raleway](/assets/images/projet-nettoyage-auto/identite-typographies.jpg)
*Extraits de la charte graphique. Nom de la marque masqué.*

## Les choix de conception

La maquette poursuit un objectif simple : **comprendre l’offre en quelques secondes et réserver en trois clics**, sans création de compte.

- **Une arborescence thématique** remplace les pages par ville : formules, réservation, témoignages, contact. La couverture géographique passe par une section dédiée avec une carte, et par un choix de ville intégré au formulaire.
- **Un tunnel de réservation en trois étapes** : choix de la formule, formulaire avec auto-complétion, paiement avec retour d’état clair, puis confirmation par e-mail avec la facture.
- **Une conception mobile-first** : boutons larges, formulaires utilisables d’une main, hiérarchie visuelle nette.
- **L’accessibilité dès la maquette** : contrastes vérifiés au-dessus de 4,5:1, focus visibles sur tous les éléments interactifs, labels et messages d’erreur explicites.

![Wireframe de la page d’accueil](/assets/images/projet-nettoyage-auto/accueil-wireframe.jpg)
![Maquette de la page d’accueil](/assets/images/projet-nettoyage-auto/accueil-maquette.jpg)
*Du wireframe à la maquette : la structure de la page d’accueil reste la même, le design vient l’habiller. Logo et nom de la marque masqués.*

![Étape 1 du tunnel de réservation sur ordinateur : indicateur de progression, récapitulatif de la formule et formulaire](/assets/images/projet-nettoyage-auto/reservation-etape-1-desktop.jpg)
![Étape 1 du tunnel de réservation sur mobile](/assets/images/projet-nettoyage-auto/reservation-etape-1-mobile.jpg)
*La première étape du tunnel, sur ordinateur et sur mobile.*

## Tester, puis corriger

La maquette a été testée en *guerrilla testing* auprès de trois utilisateurs représentatifs des deux cibles, chez eux, sur le parcours complet : accueil, formules, réservation, confirmation ou erreur.

Leurs retours ont directement modifié la maquette :

| Retour des testeurs | Correction apportée |
|---|---|
| Offres difficiles à différencier | Ajout d’un tableau comparatif des formules |
| Pas de repère pour revenir en arrière | Bouton « Retour » sur chaque écran de réservation |
| Aucune indication de l’étape en cours | Indicateur de progression dans le tunnel |
| Site jugé trop neutre, contrastes faibles | Contrastes renforcés, touches de couleur ajoutées |
| Témoignages jugés rassurants | Bloc conservé tel quel |

![Page Formules avant les tests utilisateurs : uniquement les cartes des formules](/assets/images/projet-nettoyage-auto/formules-avant-tests.jpg)
![Page Formules après les tests : un tableau comparatif ajouté sous les cartes](/assets/images/projet-nettoyage-auto/formules-apres-tests.jpg)
*La page Formules avant et après les tests : le tableau comparatif répond directement aux testeurs qui peinaient à différencier les offres.*

Une suggestion a aussi été volontairement écartée : une image de fond fixe, qui aurait nui à la lisibilité et au contraste sur mobile.

Un pré-recettage a complété ces tests : alignements, tailles de texte, focus des champs et liens du formulaire.

## Ce que je retiens

Ce projet a été extrêmement formateur, autant pour la gestion de projet que pour l’UX. Il m’a surtout appris qu’une maquette n’est jamais terminée avant d’avoir été confrontée à de vrais utilisateurs : trois tests ont suffi pour révéler des difficultés que je n’avais pas vues, comme l’absence de repère dans le tunnel de réservation. Il m’a aussi appris à trier les retours, en acceptant certains et en en écartant d’autres quand ils allaient contre la lisibilité ou l’accessibilité.

**Limites assumées** : trois testeurs seulement, des tests menés sur la version ordinateur de la maquette alors que la conception se voulait mobile-first, et une maquette non intégrée, l’intégration ne faisant pas partie de la commande : les performances réelles du futur site n’ont donc pas pu être mesurées.
