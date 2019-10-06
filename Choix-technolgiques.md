## Développement mobile

Pour cette partie, nous allons développer une application mobile avec Flutter, un framework de Google, permettant le développement multi-plateforme. Flutter s’appuie sur le langage de programmation DART (à l’origine appelé Dash), créé également par Google.

En termes d'avantages de cette technologie, nous allons les décrire selon plusieurs aspects : 

* UX : Les performances observées sont très bonnes, proches du natif. Tout est faisable, car ce qui ne serait pas proposé par Flutter, peut être créé par des ponts en vers du code natif en Swift ou en Kotlin.

* Design : Il y a la possibilité d'intégrer des animations et d'avoir accès aux composants Material.

* Développement : Sous Android Studio, IntelliJ ou encore Visual Studio Code. Moins de code à fournir, pour un même résultat natif. Documentation bien fournie. Compilation rapide car le code se recharge automatiquement quand le code est changé et ce de manière quasi instantanée.

* Maintenance : Les anciennes versions d'OS sont supportées (Android 4.1 et +/IOS 8 et +). Moins couteuse car seulement une application à corriger en cas de bug. Avenir quasiment certain de la technologie car fortement poussée par Google.

Notre volonté de ne réaliser qu'une seule application et non deux, dont une présentant uniquement les données récapitulatives du patient vient de notre idée de rassurer un patient. En effet, un médecin n'a que d'intérêt d'avoir accès à toutes les fonctionnalités de l'application, quant au patient, s'il avait sous les yeux constamment ses données, il pourrait être tenté de mal les interpréter et donc de s'inquiéter inutilement. De plus, c'est au médecin de choisir ce qu'il souhaite partager à son patient et il définit cela selon s'il est sûr des résultats et de l'état psychologique de son patient.

## Hébergement

Pour cette partie, nous avons choisi PythonAnywhere, qui présente les avantages suivants : 

* La liste des modules Python supportés est bien fournie.
* PythonAnywhere est situé en Grande Bretagne (pas très loin).
* PythonAnywhere utilise les infrastructures d'Amazon EC2 (il y a du répondant côté infrastructure).
* PythonAnywhere propose un compte "Beginner" pour découvrir gratuitement le hosting Python.
* Les prix sont abordables (le compte Hackeur à 5$/mois et compte WebDev à 12$/mois) pour le packaging.

## Stockage de données

Egalement développé et supporté par Google, Firebase est une base de données NoSQL dite "temps réel". Nous pouvons déjà établir que son utilisation se couplera très bien avec Flutter, car tous les deux développés par Google. Ses autres avantages sont : 

* Des bibliothèques clients robustes
* Support complet pour le mode hors ligne
* Un ensemble de règles de sécurité compréhensif
* Un outil de parcours de données facile d'utilisation

Firebase prévoit un compte gratuit, permettant largement de développer l'application sans payer. Pour la phase de mise en production de l'application, il faut cependant prévoir un budget d'environ 25$/mois.

## Traitements de données/API Lib utilisées

Nous allons mettre en place une API REST, qui nous semble plus simple pour effectuer des requêtes, puisque nous n'aurons pas à gérer la récupération d'un contrat SOAP et les règles plus strictes qu'une API SOAP implique. Une API REST nous permettra également d'utiliser le cache et nous fournira des réponses sous des formats tels que JSON qui seront par la suite, facilement exploitables.

## Optionnel

Pour notre stack technologique embarquée, nous allons utilisé BLE aux normes GATT pour exposer un service Bluetooth et un protocole SSI.