# Description

Ce projet a pour but de développer une application web permettant à l'utilisateur de générer une Progressive Web App (PWA) affichant les musiques d'un dossier local (de manière récursive) et offrant la possibilité d'écouter les sons grâce à un player audio ainsi que de les télécharger afin de les écouter sans connexion. L'utilisateur a la possibilité de configurer la génération de sa page, en choisissant un titre, une police d'écriture, une image de background, des liens vers ses réseaux sociaux, etc. Il est ensuite possible de partager cette page en l'hébergeant sur un serveur.

## Objectifs principaux

* Parcours récursif d'un dossier afin d'en extraire les informations (noms des dossiers/fichiers, sons avec filtre d'extension)
* Mise en place d'un player HTML5 pour lire les fichiers audio ; mp3 pour commencer (un seul pour tous les sons)
* Formulaire de configuration pour la génération de la page (titre, paragraphe de présentation, image(s), police d'écriture, email, liens réseaux sociaux, partage, etc)
* Génération du fichier HTML (avec assets ; images, css, js, etc)
* Intégration des normes pour en faire une PWA

* Design de l'application (à définir, probablement Design Material de Google)

## Objectifs secondaires

* Validation du code généré (score Lighthouse, validateur HTML)
* Offrir la possibilité de sauvegarder des sons afin de les écouter sans connexion (limité en taille)
* Envoie possible du fichier généré par email

## Objectifs optionnels

* Offrir une variété de thèmes différents à choix pour la génération du fichier HTML
* Option sans thème afin de créer son propre thème (par exemple pour héberger la page sur un site existant et conserver le design de ce site)
* Possibilité de lire tout type de fichier audio
* Récupération des illustrations (tag id3, fichier bitmap dans le dossier)
* Déploiement une fois le site static généré (c.f. Netlify, Github pages)
* Héberger sur son propre nom de domaine (c.f. .tk)