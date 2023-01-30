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

## Création d'adresses IPv6
Cette portion est optionnelle, mais conseillée si vous voulez que votre VPS fasse partie de la solution! 
Nous allons maintenant créer un block d'adresses IPv6 pour votre VPS ce qui lui donnera accès à l'Internet IPv6!
Vous remarquerez aussi que cette section du site n'est pas encore traduite...

* Cliquez sur le menu burger et choisissez **Réseaux cloud virtuel**
![Réseaux cloud virtuel](https://i.imgur.com/Wxw6pEu.png)

* Ensuite cliquez sur le réseau que nous avons créé lors de la création de notre VPS.
![](https://i.imgur.com/y7ydLd3.png)

* Ensuite cliquez sur *CIDR Blocks/Prefixes** à gauche dans le menu d'options. Cliquez sur **Add CIDR block/IPv6 prefix**. Remplissez les champs comme sur l'image. Cliquez finalement sur le bouton **Add CIDR Blocks/Prefixes**.
![](https://i.imgur.com/VuN6IQ8.png)

* Il faut maintenant assigner un block à notre réseau virtuel, cliquez sur **Sous-réseaux** à gauche et ensuite sur le subnet que l'on a créé à la création de notre VPS.
![](https://i.imgur.com/SCdSgqg.png)

* Cliquez ensuite à gauche sur **IPv6 Prefixes** et cliquez sur le bouton ![Add IPv6 Prefix](https://i.imgur.com/BXnDuAN.png) et renseignez le préfixe que vous désirez pour votre réseau. Sans entrer dans tous les détails; Oracle vous assigne un /56 pour votre compte et vous devez créer un /64 pour votre subnet. J'ai choisi 00, mais vous avez le choix de 00 à FF.
![](https://i.imgur.com/WLZtA50.png)

* Nous devons créer une règle de pare feu pour laisser passer les paquets IPv6, pour se faire cliquez à gauche dans la section **Liste de sécurité** et ensuite délectionnez la seule entrée dans le tables nommé **Default Security List for ...**
![](https://i.imgur.com/T5v9j9F.png)

* Cliquez ensuite à gauche sur **Règles sortantes** et ajoutez une règles sortante comme suit:
![](https://i.imgur.com/k526aeO.png)

* Nous reviendrons aux règles entrante plus tard! Pour le moment nous allons devoir créer une route pour l'IPv6.

* Dans le fil d’Ariane dans le haut cliquez sur votre réseau que nous avons créé au début. Une façon rapide de se déplacer dans le site.
![](https://i.imgur.com/ygYFpLj.png)

* Une fois de retour dans votre réseau virtuel, cliquez à gauche sur **Tables de routage** et cliquez sur la seule entrée dans le tableau soit **Default Route Table for ...**
![](https://i.imgur.com/TDGF1gm.png)

* Cliquez sur **Ajouter des règles de routage** et entrez les informations comme sur l'image:
![](https://i.imgur.com/x4WEDn8.png)

## Assignation des adresses IPv4 et IPv6 à notre instance, enfin!

* Cliquez sur le menu burger et choisissez Instances, ensuite choisissez l'instance que nous avons créée au départ qui devrait être prête maintenant!

* Défilez la page vers le bas pour voir le menu d'option apparaitre à gauche, choisissez **VNIC attachées** et cliquez sur le nom de votre instance.
![](https://i.imgur.com/No5SvMO.png)

* Dans le menu de gauche choisissez **Adresses IPv4** et cliquez sur ![](https://i.imgur.com/iPlymzg.png) au bout de l'adresse privée qui vous a été assignée pour votre instance et cliquez sur modifier.
![](https://i.imgur.com/6uBs1D6.png)
![](https://i.imgur.com/1CbgFWp.png)

* Le résultat devrait être comme suit:
![](https://i.imgur.com/8FUGW4G.png)

* Si vous avez opté pour utiliser l'IPv6 cliquez maintenant sur **Adresses IPv6** à gauche et ensuite cliquez sur ![](https://i.imgur.com/6Bvk03H.png) et assignez une adresse IPv6 dans le block qu'on a affecté à notre subnet plus tôt. J'ai choisi d'utiliser ":100" mais vous pouvez utiliser ce que vous voulez comme par exemple "fa5t:f00d:feed:b00b"
![](https://i.imgur.com/wCoLsTi.png)

## Configuration terminée on prends une bière!
Notre instance est maintenant configurée, elle a une adresse IPv4 réservée d'assignée et une adresse IPv6 qu'on a partiellement choisi nous même. On se récompense avec une bonne bière et le prochain tutoriel nous montrera comment s'y connecter et installer Docker + Portainer et Nginx Proxy Manager. Nous allons aussi installer Wireguard pour créer un serveur VPN. 

Nous verrons aussi plus tard comment créer des règles routage iptables pour accepter des connexions à votre VPS et router tout ça à travers le tunnel wireguard à votre serveur à la maison. 
