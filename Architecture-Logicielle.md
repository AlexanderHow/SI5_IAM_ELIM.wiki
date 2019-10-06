## Architecture

Elle sera définie selon le schéma suivant : 

![Architecture](https://github.com/AlexanderHow/SI5_IAM_ELIM/blob/master/docs/arcitecture.jpg)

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

## Mock-ups



## Justifications

* Notre GUI devant avoir accès à un certain nombre de capteurs, nous ne pouvons pas faire du 100% Web. Nous devons aussi prévoir un mode hors-connexion au cas où la connexion réseau serait mauvaise dans une chambre d’hôpital, car en aucun cas un patient ne devrait pas avoir accès aux conseils fournis par l'application. Or, avec du Web total, nous ne pourrons pas fournir une telle fonctionnalité.

* Sans programme d'acquisition de données, il sera bien difficile pour nous de fournir un quelconque diagnostic. En effet, même si tout se fait au cas pas cas en médecine, il faut avoir connaissance et avoir "appris" un grand nombre de cas précédents pour se juger compétent. Sans cela, le diagnostic risque d'être mauvais, voir faux, ce qui pourrait entraîner des conséquences dramatiques.

