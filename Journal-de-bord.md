# Suivi du projet

## 24 janvier 2020

* Relecture et mise en forme finale du rapport
* Délivrables

## 23 janvier 2020

* Rédaction du rapport
* Regénération des trois exemples de PWA

## 22 janvier 2020

* Rédaction du rapport
* Amélioration du thème Materialize Dark
* Corrections de bugs dans le fichier common.js
* Déploiement de trois exemples de PWA générées sur [Github Pages](https://qtipee.github.io)

## 21 janvier 2020

* Rédaction du rapport

## 20 janvier 2020

* Rédaction du rapport

## 14 janvier 2020

* Mise en ligne d'un exemple d'application générée (afin de tester plus efficacement l'application)
* Amélioration du score Lighthouse
* Sélection d'un thème (depuis l'application génératrice) et adaptation du template HTML ainsi que des assets css/js
* Fonctions de template pour générer le HTML d'un fichier et d'un dossier (construction de la structure en arbre) dépendant du thème sélectionné
* Testing général des fonctionnalités (Chromium, Firefox et Safari sur Mac ; Chromium et Firefox sur Android ; Safari sur iPhone) : problèmes de lecture des sons avec Safari sur Mac et iPhone (Unhandled Promise Rejection: NotSupportedError: The operation is not supported.)

## 13 janvier 2020

* Rédaction du rapport

## 10 janvier 2020

* Amélioration du design d'une application générée dans le but de déployer un exemple

## 6 janvier 2020

* Rédaction du rapport

## 4 janvier 2020

* Améliorations PWA : ajout de champs pour le fichier manifest de l'application générée
* Écoute continue (testée et fonctionnelle)

## 4 janvier 2020

* Améliorations PWA : Audit PWA (tous les tests passent, sauf la redirection HTTPS, voir issue #9)
* Améliorations PWA : Audit Performance/Accessibility/Best Practices/SEO

## 27 décembre 2019

* Début du rapport (disponible sur [Google Doc](https://docs.google.com/document/d/1Aqr4rAnuiudxIk1gXg2Ho69ZNh6FjUgAweRIXZEnWcg/edit#))
* Début des améliorations PWA (Google Audit, amélioration score Lighthouse)

## 17 décembre 2019

* Mise en cache fonctionnelle des fichiers audio
* Amélioration des Service Workers

## 10 décembre 2019

* Download (via Fetch API) d'un fichier sur le serveur web, puis ajout de ce fichier dans un fichier zip (en construction)
* Réorganisation des fichiers JavaScript

## 4 décembre 2019

* Téléchargement (de manière récursive) d'un dossier
* Réorganisation du code (app.js) et ajout de commentaires

## 3 décembre 2019

* Avancement sur le téléchargement d'un dossier (problème à résoudre avec les promesses)

## 2 décembre 2019

* Mise en cache (de manière récursive) d'un dossier

## 26 novembre 2019

* Avancement dans la création des thèmes de base et de la manière de les incorporer au fichier ZIP

## 23 novembre 2019

* Réflexions sur la manière de mettre en cache/télécharger un dossier
* Début d'implémentation de la mise en cache/téléchargement d'un dossier

## 22 novembre 2019

* Mise en cache d'un fichier son
* Téléchargement d'un fichier son

## 20 novembre 2019

* Ajout d'un select permettant de choisir le thème de l'application à générer (option sans thème disponible)
* Modification des priorités du cahier des charges (voir issue #8)

## 12 novembre 2019

* Action « Random » (à améliorer, voir issue #6)
* Balises h* pour les dossiers contenant les fichiers audio
* Affichage du son en écoute

## 11 novembre 2019

* Réflexions sur l'implémentation de l'action « Random »

## 9 novembre 2019

* Ajout d'un attribut data-id à chaque fichier audio afin de faciliter l'implémentation des différentes actions du player audio
* Action « Next »
* Action « Previous »
* Auto play fichier suivant on ended
* Action « Rewind »

## 5 novembre 2019

* Reconstruction de la structure arborescente du dossier téléchargé
* Ajout des dossiers et fichiers téléchargés au fichier zip (application générée)
* Création de la structure HTML affichant les fichiers audio et permettant de les écouter ainsi que de les télécharger
* Réflexions sur la manière d'implémenter les différents contrôles du player audio (next, previous)

## 4 novembre 2019

* Implémentation de la création d'une structure en arbre (Map) en fonction des fichiers audio téléchargés (possibilité d'amélioration ; une issue est ouverte pour cela)

## 30 octobre 2019

* [Mise en ligne d'une version démo (branche master)](https://he-arc.github.io/pwa-playlist-generator/app/)
* Progression dans la création d'une structure en arbre des fichiers et dossiers téléchargés

## 29 octobre 2019

* Upload des sous-dossiers
* Filtre pour ne garder que les fichiers audio
* Affichage de la liste des fichiers audio avec leur webkitRelativePath
* Réflexion sur la manière de générer la structure en arbre

## 28 octobre 2019

* Intégration de JSZip
* Génération d'un fichier zip contenant tous les fichiers et dossiers indispensables pour la PWA
* Implémentation de la mise en cache d'un fichier son (via un lien download)
* Solution trouvée afin de mettre en cache automatiquement certains fichiers sons spécifiques

## 22 octobre 2019

* Implémentation des service workers et du manifest (**pour index.html, non pas pour la page générée !**)
  * Mise en cache des fichiers
  * Fonctionnement hors-ligne de l'application
  * Installation de l'application
* Importation du planning dans le wiki
* Recherches sur la création de fichier d'archive en JS

## 16 octobre 2019

* Génération de la page avec les sons du dossier sélectionné
* Player audio fonctionnel avec les sons de la page générée

## 8 octobre 2019

* Fin de l'implémentation du guide d'exemple
* Avancement dans la génération du fichier HTML

## 7 octobre 2019

* Diagramme de Gantt revu
* Documentation sur les PWA (guide de Google)
* Début de l'implémentation du guide d'exemple (https://codelabs.developers.google.com/codelabs/your-first-pwapp/#0)

## 1er octobre 2019

* Liste des tâches revue
* Diagramme de Gantt (créé pour les objectifs principaux, à valider)
* Implémentation fonctionnelle pour (branche 'base') :
  * Upload le contenu d'un dossier
  * Créer une liste des fichiers sons (liste de liens)
  * Update de la source du player audio et lecture du son associé quand un lien est cliqué

## 26 septembre 2019

* Début de l'implémentation (fichier HTML avec player audio, upload directory input, js)

## 25 septembre 2019

* Liste des tâches revue et améliorée
* Création de la planification
* Recherches supplémentaires pour l'état de l'art

## 19 septembre 2019

* RDV avec M. Grunenwald pour faire le point sur le cahier des charges
* Cahier des charges et liste des tâches (à valider)

## 17 septembre 2019

* Premier rdv avec David Grunenwald : définition du projet, mise en place des premiers objectifs/échéances, création du projet sur le Github de la HE-Arc
* Lecture du rapport d'un ancien projet P3 PWA : https://github.com/HE-Arc/progressive-web-app/blob/master/Rapport/Rapport%20de%20projet%20NextStop%20-%20Anthony%20Fleury.pdf
* Documentation sur les PWA : https://developers.google.com/web/progressive-web-apps/
  * Service Workers : https://developers.google.com/web/fundamentals/primers/service-workers/
  * Manifest : https://developers.google.com/web/fundamentals/web-app-manifest/
  * Web Push Notification : https://developers.google.com/web/fundamentals/push-notifications/
  * Lighthouse : https://developers.google.com/web/tools/lighthouse/
* Recherches pour l'état de l'art : https://github.com/HE-Arc/pwa-playlist-generator/wiki/État-de-l'art
* Lecture d'un guide pour PWA avec Vue JS, Webpack et Material Design : https://blog.sicara.com/a-progressive-web-application-with-vue-js-webpack-material-design-part-1-c243e2e6e402
* Début de la rédaction du cahier des charges