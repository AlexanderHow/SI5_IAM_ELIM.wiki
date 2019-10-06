## Introduction

Ce projet sera réalisé dans le cadre du cours de terminaux mobiles (ELIM) de la majeur IAM. Il consistera à intégrer un terminal mobile dans un contexte embarqué. Ainsi des communications entre capteurs, composants embarqués et avec des services web seront démontrées.


## Membres

- Quentin Moreau
- Olivia Osgart
- Alexandre Howard


## Sujet

Nous désirons développer une application mobile et/ou tablette pour les médecins/aides-soignants.

L'application consistera dans une première partie en la récupération et la gestion des dossiers patient grâce à notre service web. En complément, le service d'agenda de google pourra être utilisé afin d'attacher des évènements aux dossiers patient (exemple : des rappels de prise de médicaments). Notre service web quant à lui servira au stockage et à la mise à jour des dossiers patient mais aussi à l'application d'un algorithme de Clustering (type k-means ou équivalent avec un nombre de cluster modulable selon la classification) sur ces derniers. Cela permettra de déterminer à l'avance de quel type de pathologie/maladie le patient est atteint. Ainsi nous proposerons sur l'application des orientations/aides quant au traitements ou soins à prodiguer au patient, en plus des informations sur son dossier. Cette classification permettra aussi de définir un niveau de "gravité" concernant l'état du patient. Ce qui permettra d'envisager un ordre de priorité entre les patients pour les rondes du personnel médical mais aussi des mesures pour réduire le stress du patient causé par l'annonce de la gravité de son état.

La seconde partie de l'application concerne la collecte de mesures médicale en usant de différents capteurs.
En cela nous songeons, dans un premier temps, à utiliser les capteurs du smartphone pour réaliser des mesures sommaires. Ensuite nous envisageons d'étendre l'utilisation de capteurs pour des mesures médicales à un ensemble de systèmes embarqués implémentant notre stack technologique compatible avec notre application. Cette extension restera simple pour le cadre du prototypage de notre application.
Nous voulons utiliser, sur smartphone, les capteurs tels que l'accéléromètre, le gyroscope et le podomètre (pour réaliser des examens d'efforts ou pour mesurer les réflexes ou la stabilité musculaire d'un patient), le capteur de proximité (pour des tests de vision) ou encore la caméra (pour mesurer le rythme cardiaque). Les hautparleurs pourront aussi servir pour des tests d'audition.
Quant à l'extension aux capteurs de systèmes embarqués, la stack technologique que nous pourrons mettre en place permettra une adaptation at runtime de l'application à ces systèmes. Cela consistera en l'implémentation du protocole Simple Sensor Interface et de la communication BLE (bluetooth). Cette implémentation permettra à tout système de se décrire à l'application et donc à cette dernière de s'adapter aux capteurs présentés par les systèmes embarqués (que ce soit en termes d'interaction mais aussi en termes d'affichage des données).

Cette seconde partie de l'application sera bien entendu liée à la première. En effet l'utilisateur (médecin ou aide-soignant entre autres) pourra venir enrichir le dossier du patient avec les mesures qu'il aura effectué via l'application. Les données récoltées serviront alors à mieux affiner la classification du dossier en plus de renforcer les informations concernant l'état du patient. 
 
Les communications misent en œuvre pour augmenter l'intelligence du système sont donc :
- les communications avec l'ensemble des capteurs du terminal mobile
- les communications (et adaptations dynamiques) entre le terminal mobile et les modules embarqués de mesures médicales
- les communications entre le terminal mobile et un ensemble de services web liés au dossier patient et au traitement/classification de ce dossier.


## Scénario

Quentin est médecin, il entre dans la chambre d'une de ces patients, Olivia. 

Grâce à l'identifiant de patient d'Olivia, Quentin récupère, via notre web service, le dossier d'Olivia.
Quentin consulte alors les différentes pathologies dont souffre Olivia ainsi que les suggestions de traitements que lui fournit l'application à l'issue du résultat de la classification du dossier d'Olivia. Quentin s'exécute et administre les soins conseillés.
Olivia, inquiète de son état, interroge Quentin. Ce dernier voit que l'application à classifier le dossier d'Olivia comme un cas assez grave et lui conseille de rassurer la patiente pour ne pas lui causer du stress. Quentin veille donc à rassurer Olivia pour que le stress ne ralentisse pas sa guérison.

Avant de terminer sa visite, Quentin désire faire quelques mesures médicales. 

Il fait donc faire un test de vision à Olivia depuis l'application. Une image s'affiche sur l'écran du smartphone de Quentin et ce dernier demande à Olivia de tenir le smartphone à une distance où elle voit l'image la plus nette. Le capteur de proximité permet alors de mesurer la distance entre le smartphone et Olivia et ainsi d'en déduire la distance focale des yeux d'Olivia. Quentin ajoute cette mesure au dossier d'Olivia, dont une des pathologies concerne la vue.

Ensuite Quentin désire mesurer la tension d'Olivia, pour ce faire, il connecte son smartphone à un de nos systèmes embarqués de mesures médicales via le bluetooth. Puis il configure au besoin le système (si le système s'est décrit comme ayant besoin d'une configuration en entrée) et visualise les mesures récoltées par le système embarqué pour la tension présent dans la chambre d'Olivia. Il ajoute ensuite ces mesures au dossier d'Olivia. 

Ainsi les mesures effectuées lors de cette visite ont permis de mieux classifier le dossier d'Olivia et de constater que son état n'était pas aussi grave qu'initialement annoncé.


## Liste Capteurs

Smartphone :
 - Accéléromètre
 - Gyroscope
 - Podomètre
 - Capteur de proximité
 - Caméra
 - Compléments aux capteurs : écran, haut-parleurs

Extension embarquée :
  - Microcontrôleur type Genuino101
  - Capteur quelconque que nous avons déjà à Polytech (exemple : touch sensor, capteur de pression ...)
  
Note : Dans le cadre d'un prototype et dans l'optique de simplement montrer que notre stack technologique permet de s'adapter à et d'utiliser un système embarqué quelconque de mesures médicales, cela sera suffisant.


## Planning

Les sprints représentent une période de temps d'une semaine.

Sprint 0 : (current)
- Mise en place de l'environnement technologie. 
- Définition claire de notre sujet (livrée ici). 
- Renseignement et documentation.
- Planification.
- Mock ups.

Sprint 1 :
- Affichage d'un dossier patient mocké.
- Utilisation d'un capteur du téléphone pour effectuer une mesure.

Sprint 2 :
- Mise en place de notre service web pour remplacer le mocking du dossier patient affiché. Préparation à l'intégration d'un algorithme de Clustering
- Incrément de l'usage des capteurs du smartphone pour les mesures. Mise en place d'un vrai cas d'utilisation (exemple : test de vision)

Sprint 3 : 
- Expérimentations.
- Usage de données plus conformes à la réalité.
- Première mise en place et utilisation d'un algorithme de Clustering sur ces données.

Sprint 4 :
- Implémentation côté service web de l'interprétation de la classification (niveau de gravité du dossier, conseils pour les soins).
- Adaptation de l'interface de l'application mobile à cette nouvelle fonctionnalité.
- Implémentation de la liaison entre mesures médicales et dossier patient pour affiner la classification.

Sprint 5 :
- Implémentation de la stack embarqué.
- Intégration d'un module embarqué de mesures médicales.
- Ajout de la possibilité d'interagir avec le module embarqué depuis l'application mobile.

Sprint 6+: TBD


## Architecture

![Architecture](https://github.com/AlexanderHow/SI5_IAM_ELIM/blob/master/docs/arcitecture.jpg)

## Mock ups

![Mock ups]()
