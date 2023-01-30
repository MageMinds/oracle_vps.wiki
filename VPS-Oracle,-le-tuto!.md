# Introduction
Ce document vous aidera à construire un VPS avec Oracle et leur offre gratuite. La particularité de ce VPS c’est qu’il vous offre des processeurs ARM au lieu des traditionnels x86.

L’offre gratuite pour la vie d’Oracle inclus 4 cœurs ARM Ampere et 24 Go de mémoire vive. Il vous offre aussi 10 To de téléversement. Dans les terme d’engagement vous n’êtes pas supposé faire des choses illégales avec votre connexion, donc faire du torrent n’est pas conseillé. N’oubliez jamais que votre identité réelle est attachée à ce VPS.

Vous devez vous créer un compte en vous rendant à l’adresse https://cloud.oracle.com/. Vous devez utiliser un navigateur vanille, C’est-à-dire un navigateur sans bloqueur de publicité ou tout autre plugin. J’utilise Edge pour se faire, car je n’y ai installé aucun outil de retrait de publicité ou fait de configuration quelconque pour bloquer des pop-ups. Bref Edge sans tambour ni trompette tel qu’il est configuré quand on l’ouvre pour la première fois.

On vous demandera tout plein d’information, vous devez entrer des informations valide car leur système de détection de compte multiples et invalide est assez facile à frustrer!

Ensuite viendra le temps de choisir votre région, je suis du Québec, j’ai donc choisi Montréal.

## Création de votre instance
Dès que votre compte est approuvé et créé vous aurez l’opportunité de créer votre première instance. 
Une fois dans Oracle Cloud :
* Cliquez sur le menu burger en haut à gauche et choisissez Instances
![](https://i.imgur.com/PJMD0yJ.png)

* Une fois sur la page des Instances vous aurez l’impression qu’on ne peut rien faire, vous devez choisir un compartiment, c’est-à-dire le nom du réseau que vous avez choisi lors de la création de votre compte.
![](https://i.imgur.com/yCbj1ac.png)

* Lorsque vous aurez choisi votre compartiment vous pourrez cliquer sur le bouton ![](https://i.imgur.com/UWaQIdX.png)

* Donnez un nom à votre instance, je vais utiliser le nom "oracle-vps-tuto"

* Dans la section **Image et forme** vous devez cliquer sur "Modifier" car nous devons changer des paramètres. Faites correspondre aux images ci dessous.
![](https://i.imgur.com/XyiaqUY.png)
![](https://i.imgur.com/Ce8yKeT.png)

* Dans la section **Fonctions de réseau** choisissez "Créer un réseau cloud virtuel et remplissez les information comme bon vous chantent. Petite particularité contre productive, choisissez de **Ne pas affecter d'adresse IPv4 publique**. Nous allons aller en réserver une au lieu de se faire affecter une adresse éphémère.
![](https://i.imgur.com/KEx2nTQ.png)

* Dans la section Ajouter des clés SSH, vous devez sois renseigner votre clé publique si vous en avez déjà une ou vous demandez au site de vous en générer une. Pour le tuto je vais assumer que vous n'en avez pas et je vais en générer à partir du site. Il est impossible de se connecter SSH à votre VPS dans avoir une paire de clé ECDSA/RSA.

* Cliquez donc sur "Enregistrer la clé privée" et ensuite sur "Enregistrer la clé publique"
![](https://i.imgur.com/RBlELcU.png)

* Nous devons aussi ajuster la taille du volume de d'initialisation, Oracle nous donne droit à 200 Go gratuitement.
![](https://i.imgur.com/T60JQmy.png)

* Finalement cliquez sur ![](https://i.imgur.com/xDad2Vh.png)

## Création d'une adresse IPv4 réservée
Nous allons se créer une adresse IPv4 réservée qui ne changera pas automatiquement à chaque fois que l'on change notre VPS. Bref l'adresse IP sera réservée dans notre compte et pourras être assignée à n'importe quel VPS que nous allors se créer dans le futur.

* Cliquez sur le menu burger et choisissez **Fonctions de réseau** et ensuite choisissez **Adresses IP publiques réservées**
![](https://i.imgur.com/Zu3xfJO.png)

* Cliquez sur ![Réserver une adresse IP publique](https://i.imgur.com/cjOPTmE.png) et remplissez les champs comme suit:
![](https://i.imgur.com/Ghzgmv4.png)
