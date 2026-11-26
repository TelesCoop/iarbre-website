---
title: "Usages"
description: "Plan Climat, cours d'école, 300 000 arbres, îlots de chaleur : comment la Métropole de Lyon et ses partenaires utilisent les données IA·rbre."
layout: usages
map: "https://carte.iarbre.fr"

header:
  eyebrow: "Usages"
  title: "Ce que les territoires font avec IA·rbre"
  text: "Diagnostiquer, décider, agir, suivre : les services de la Métropole de Lyon, les communes et leurs partenaires s'appuient sur les données IA·rbre pour adapter la ville au dérèglement climatique."

figures:
  - value: "150"
    picto: "pictos/ok150.png"
    text: "visiteurs uniques par mois sur la carte, un outil destiné aux professionnels de l'urbanisme et du climat"
  - value: "4"
    picto: "pictos/4directionsmetiers.png"
    text: "directions métiers qui travaillent ensemble : Plan Climat, Patrimoine végétal, Urbanisme et Cycle de l'Eau"
  - value: "5 min"
    picto: "pictos/timing.png"
    text: "par visite en moyenne ; 80 visites par mois dépassent 3 minutes, certaines durent jusqu'à 2 h"
  - value: "SIG"
    picto: "pictos/SIG.png"
    text: "Données également récupérées via des flux WFS, WMS et les rasters en accès direct pour être retravaillées dans les SIGs des services"
figures_note: "Calques les plus consultés : vulnérabilité à la chaleur, confort thermique, ombre, et croisement plantabilité × vulnérabilité."

intro:
  picto: "pictos/dameok.png"
  title: "Des données pour aider à la décision dans les grands plans réglementaires comme le Plan Climat"
  text: "Toute intercommunalité de plus de 20 000 habitants doit adopter un [Plan Climat Air Énergie Territorial](/actualites/pcaet-agir-localement-pour-le-climat/) (PCAET) et le faire vivre en quatre temps : diagnostic, stratégie, programme d'actions, suivi. Les calques IA·rbre (plantabilité, vulnérabilité à la chaleur, inventaire du végétal [Végéstrate](/vegestrate/), confort thermique à l'échelle de la rue, ombrage, intégrité de la biodiversité) sont utilisés à chacune de ces étapes. Elles sont également utilisées pour d'autres grands plan : Plan Nature, PLU-H, etc ainsi que pour le suivi de politiques publiques et des projets dans les communes."

steps:
  - title: "Diagnostiquer"
    picto: "pictos/etape1.png"
    text: "Mobiliser des données à forte valeur ajoutée pour comprendre où sont les vulnérabilités."
    stories:
      - title: "Cartographier la vulnérabilité à la chaleur, de jour comme de nuit"
        themes: ["Chaleur"]
        problem: "Où les habitants sont-ils les plus exposés lors des épisodes de forte chaleur ? Il faut croiser l'exposition avec des critères économiques et sociaux."
        data: "Le calque de vulnérabilité produit par l'équipe Plan Climat, rendu visible sur la carte IA·rbre : chaque zone détaille exposition, sensibilité et difficulté à faire face, de jour comme de nuit. Complété par les calques de confort thermique et d'ombre."
        access: "Carte en ligne, avec une interface conçue pour ce calque"
        support: "Conception de l'interface cartographique avec l'équipe Plan Climat, en veillant à rendre accessibles la méthodologie et les sous-facteurs."
        who: "Métropole de Lyon, Plan Climat"
        result: "Identifie les secteurs les plus sensibles à la chaleur pour orienter les actions d'adaptation du PCAET."
        link: "/actualites/vulnerabilite-chaleur-lyon/"
      - title: "Affiner l'étude des îlots de chaleur urbains"
        featured: true
        themes: ["Chaleur", "Végétation"]
        problem: "Modéliser les îlots de chaleur à l'échelle de la ville demande une description fine de la végétation, arbre par arbre."
        data: "Végéstrate : herbe, arbustes et arbres cartographiés à 20 cm avec leur hauteur, sur toute la ville."
        access: "Flux SIG"
        support: "Explication des données : méthode de production, strates, limites selon les typologies urbaines."
        who: "Météo-France, pour une étude commandée par la Ville de Lyon"
        result: "Intègre Végéstrate dans sa modélisation du climat urbain et des îlots de chaleur."
        link: "/vegestrate/"
      - title: "Mesurer l'accès des habitants au végétal (3-30-300)"
        themes: ["Végétation"]
        problem: "3 arbres visibles depuis chaque logement, 30 % de canopée par quartier, un parc à moins de 300 m : où en est le territoire ?"
        data: "Calque 3-30-300 avec un premier travail sur la méthodologie : qu'est-ce qu'un quartier, comment définir un parc de « qualité ». Puis un travail technique pour produire les trois indicateurs cartographiés sur toute la Métropole."
        access: "Carte en ligne avec interface conçue pour le calque et flux SIG"
        support: "Vulgarisation de ce concept très sensible à la méthode et de ses limites. Explications sur les hypothèses que nous avons prises pour produire les données."
        who: "Villes de Lyon et de Villeurbanne, évaluation des politiques publiques"
        result: "Suivent où en est le territoire sur chacun des trois objectifs."
        link: "/vegestrate/"

  - title: "Décider"
    picto: "pictos/etape2.png"
    text: "Se fixer des objectifs suite au diagnostic."
    stories:
      - title: "Concevoir une aide à la végétalisation des espaces privés"
        themes: ["Végétation"]
        problem: "Une grande part du végétal se trouve dans les jardins et les cours privés. Combien, et où, pour cibler une politique de soutien ?"
        data: "Végéstrate : le végétal mesuré par strate y compris dans les jardins et cours privés, que les inventaires du patrimoine public ne couvrent pas."
        access: "Flux SIG, pour des traitements en interne"
        support: "Explication des données et des limites selon les typologies urbaines."
        who: "Métropole de Lyon, Plan Climat"
        result: "Produit des statistiques sur le végétal en domaine privé pour élaborer la politique publique de soutien à la végétalisation du PCAET."
        link: "/vegestrate/"
      - title: "Élaborer le schéma directeur de végétalisation"
        themes: ["Végétation"]
        problem: "Définir à l'échelle de la métropole où et comment renforcer la place du végétal. Ce schéma directeur rentre dans la composition réglementaire du Plan Nature."
        data: "Végéstrate et calque de plantabilité : où se trouve le végétal aujourd'hui, et une information sur les zones favorables pour en ajouter."
        access: "Flux SIG"
        support: "Mise à disposition des données. Explication des données."
        who: "UrbaLyon, agence d'urbanisme de l'aire métropolitaine lyonnaise"
        result: "S'appuie sur ces données, parmi d'autres, pour construire le schéma directeur de végétalisation."
        link: "/vegestrate/"
      - title: "Quantifier les espaces végétalisés à préserver du PLU-H"
        themes: ["Végétation"]
        problem: "Le PLU-H protège des espaces végétalisés. Quel est leur état actuel, et quel est leur potentiel ?"
        data: "Végéstrate et calque de plantabilité : surface végétalisée actuelle par strate et potentiel de plantation de chaque espace."
        access: "Carte en ligne, pour explorer les données et les facteurs d'occupation des sols"
        support: "Modifications de certaines règles de calculs du calque de plantabilité et du post-traitement pour la prise en compte de règles métiers."
        who: "Métropole de Lyon, urbanisme"
        result: "Objective le statut actuel et le potentiel de chaque espace végétalisé à préserver. Servira d'outil de dialogue avec les communes."
        link: "/vegestrate/"

  - title: "Agir"
    picto: "pictos/etape3.png"
    text: "Intervenir de manière opérationnelle et concrète sur le terrain."
    stories:
      - title: "Prioriser la végétalisation des cours d'école"
        featured: true
        themes: ["Végétation", "Chaleur"]
        problem: "Quelles cours d'école végétaliser en premier ?"
        data: "Végéstrate : part d'herbe, d'arbustes et d'arbres dans chaque cour, à 20 cm de résolution."
        access: "Flux SIG de la donnée vectorielle, pour la croiser avec la donnée interne de surface des cours d'école"
        support: "Explication des données."
        who: "Villes de Lyon et de Villeurbanne"
        result: "Se font une première idée des cours prioritaires, orientent leurs relevés de terrain et croisent avec leurs critères internes."
        link: "/vegestrate/"
      - title: "Trouver de la place pour 300 000 arbres"
        featured: true
        themes: ["Végétation"]
        problem: "Dans le cadre du plan Nature, la Métropole vise 30 % de canopée, soit près de 300 000 arbres à planter à l'horizon 2030. Certaines zones sont évidentes mais ne suffisent pas : il faut trouver les petits espaces auxquels on ne pense pas."
        data: "Calque de plantabilité : un indice de plantabilité sur tout le territoire, issu du croisement de 35 jeux de données (réseaux, voirie, bâtiments, rails...)."
        access: "Flux SIG pour le SIG interne, et carte en ligne avec interface conçue pour le calque pour les non-spécialistes"
        support: "Explication des données et de ce qu'il est possible de faire avec. Mise en avant des formes urbaines plus ou moins favorables. Évolution du calque en 2026 suite aux retours métiers."
        who: "Métropole de Lyon, gestion des espaces verts"
        result: "Croise le calque avec sa connaissance des réseaux et des sols pour repérer de nouveaux emplacements."
        link: "/actualites/origine-calque-plantabilite/"
      - title: "Repérer les zones plantables oubliées"
        themes: ["Végétation"]
        problem: "Les équipes connaissent bien leurs zones plantables. Peuvent-elles en trouver d'autres ?"
        data: "Calque de plantabilité : toutes les zones plantables de la commune, y compris celles hors des radars."
        access: "Flux SIG pour le SIG interne, et carte en ligne pour les non-spécialistes"
        support: "Explication des données."
        who: "Ville de Rillieux-la-Pape"
        result: "Repère des zones plantables auxquelles ses équipes n'avaient pas pensé."
        link: "/actualites/origine-calque-plantabilite/"

  - title: "Suivre"
    picto: "pictos/etape4.png"
    text: "Mesurer les effets des adaptations dans la durée."
    stories:
      - title: "Suivre l'évolution du végétal sur un mandat"
        themes: ["Végétation"]
        problem: "Comment évaluer une politique de végétalisation d'un mandat à l'autre ?"
        data: "Végéstrate : recalculé automatiquement à chaque nouvelle prise de vue aérienne, avec des scripts versionnés. Les millésimes se comparent entre eux, y compris avec les campagnes passées."
        access: "Carte en ligne et flux SIG."
        support: "Explication des données et calcul des millésimes."
        who: "Métropole de Lyon"
        result: "Suit les résultats des politiques de plantation et leur adéquation avec les objectifs du PCAET."
        link: "/vegestrate/"
      - title: "Atlas des espaces boisés sans gestionnaire"
        themes: ["Végétation"]
        problem: "Pour bien entretenir le végétal existant, il faut pouvoir repérer les parcelles sans gestionnaire identifié."
        data: "Végéstrate : grâce à l'identification précise du végétal croisée avec les parcelles Métropole, le domaine public (hors Espace Naturel Sensible et zones de mesures compensatoire) et une donnée interne de gestion nous identifions ons une sous-sélection de parcelles dont le statut doit être clarifié pour mieux les entretenir."
        access: "Flux SIG et partage direct d'un fichier SIG."
        support: "Filtrage sur la strate d'intérêt puis croisement avec des données fournies."
        who: "Métropole de Lyon, patrimoine végétal"
        result: "A partir de l'atlas vont pouvoir investiguer sur cette liste de parcelles et attribuer un gestionnaire."
        link: "/vegestrate/"

next:
  title: "Ce que nous construisons avec vous"
  text: "IA·rbre évolue avec les besoins des territoires. Certains usages sont en cours de construction avec les services."
  items:
    - title: "Repérer les espaces refuges de chaleur"
      themes: ["Chaleur"]
      problem: "Identifier des lieux souvent délaissés mais plus supportables lors des fortes chaleurs, pour y proposer des usages temporaires l'été (urbanisme transitoire)."
      data: "Calque de confort thermique"
      access: "Flux SIG et carte en ligne avec interface conçue pour le calque pour les non-spécialistes"
      who: "Métropole de Lyon, Plan Climat (travail en cours)"
    - title: "L'eau en ville"
      themes: ["Eau"]
      problem: "Gestion de l'eau et désimperméabilisation : nos travaux sont en cours autour des questions de ruissellement notamment mais sans cas d'usage abouti à ce jour. Vous avez un enjeu sur l'eau ? Construisons-le ensemble."
      who: "Métropole de Lyon, cycle de l'eau (équipe Ville perméable)"
      link: "/actualites/ville-permeable-lyon/"
      contact: true
    - title: "Vos usages"
      themes: []
      problem: "Vous utilisez IA·rbre ? Racontez-nous : votre cas peut aider d'autres territoires."
      contact: true

cta:
  picto: "pictos/etsurvotreterritoire.png"
  title: "Et sur votre territoire ?"
  text: "Explorez la carte, ou contactez-nous pour en parler, que vous soyez à la Métropole de Lyon ou que vous souhaitiez reproduire IA·rbre sur un autre territoire."
---
