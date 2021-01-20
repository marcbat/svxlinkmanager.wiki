# Documentation

<ul>
<li><a href="#install">Installation et premier démarrage</a></li>
<li><a href="#accueil">Accueil</a></li>
<li><a href="#salons">Salons</a></li>
<li><a href="#echolink">Echolink</a></li>
<li><a href="#radio">Profil radio</a></li>
<li><a href="#wifi">Wifi</a></li>
<li><a href="#update">Mise à jour</a></li>
</ul>

# Installation et premier démarrage <a id="install"></a>

Le plus simple pour tester SvxlinkManager est de télécharger une image clé en main. 
Pour faire cela, rendez vous sur la page de la dernière [release](https://github.com/marcbat/svxlinkmanager/releases/tag/1.0.0)

Télécharger le fichier svxlinkmanager-x.x.x.img.7z, décompressez le et installer le sur une carte SD. Une carte de 4Gb et suffisante.
Cette image a été réalisée sur la base d'une image Spotnik 3.1. pour vous y connecter par SSH et root, vous pouvez utiliser le mot de passe spotnik.

Pour vous connecter à SvxlinkManager, il vous suffit d'utiliser un navigateur et de saisir l'adresse IP de votre svxlink.

Une fois sur la page de connexion, vous devez utiliser admin@svxlinkmanager.com comme utilisateur et Pa$$w0rd comme mot de passe.

Par défaut, les salons sont configurés avec le call (CH) SVX4LINK H. Vous devez impérativement le changer dans la section Salons.

# Accueil <a id="accueil"></a>

La page **Accueil** de SvxlinkManager vous permet de choisir le reflector ou la configuration Echolink à laquelle se connecter. Elle liste la totalité des « Salons » Svxlink et Echolink configurés.

Vous pouvez également vous déconnecter totalement de Svxlink.

Sur cette page, vous pouvez suivre l’activité du salon courant.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Accueil.png)

1.	Le call de la station en émission
2.	La liste des Salons et Echolink configurés
3.	La liste des nœuds ou stations connectés au salon courant

# Salons <a id="salons"></a>

Sur la page **Salons**, vous pourrez parcourir, ajouter et modifier les connexions au Svxlink reflector.

## Voir les salons

![](https://github.com/marcbat/svxlinkmanager/wiki/images/SalonListe.png)

Sur cette première vue s'affiche un résumé des salons configurés.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/HomeIcon.png) Indique le salon par défaut.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/TimerIcon.png) Indique que le salon est temporisé. Il retournera au salon par défaut après une période d'inactivité de 3 minutes. Par inactivité, il faut comprendre: aucun noeud n'est passé en émission.

## Créer un salon

![](https://github.com/marcbat/svxlinkmanager/wiki/images/SalonCreate.png)

Dans cette vue, vous pourrez indiquer la configuration d'un nouveau Svxlink reflector.

* **Nom du salon**: Le nom du salon s'affiche dans le menu déroulant de la page d'accueil. Choisissez un nom unique pour vous retrouver plus facilement.
* **Annonce vocale**: Choisissez un fichier son, au format .wav, qui sera joué lors de la connexion au Svxlink reflector.
* **Adresse du reflector**: L'adresse internet, sans le port, du Svxlink reflector.
* **Port**: Le port sur lequel est exposé le Svxlink reflector. En général, il s'agit du port 5300.
* **Indicatif annoncé**: Il s'agit de l'indicatif qui sera annoncé vocalement, à interval régulier, par svxlink.
* **Utilisateur svxlinkreflector**: Le nom d'utilisateur qui sera utilisé pour vous connecter au Svxlink reflector. C'est aussi le nom qui s'affichera sur la page d'accueil dans la liste des noeuds connectés. 
* **Mot de passe**: Le mot de passe utilisé pour vous connecter au Svxlink reflector. Il sera utilisé en combinaison avec l'utilisateur Svxlink reflector.
* **Salon par défaut**: Si coché, ce salon sera celui vers lequel reviendront les salons temporisés.
* **Temporisé**: Si coché, le salon basculera automatiquement vers le salon par défaut si aucun noeud ne passe en émission durant 3 minutes. 

## Echolink <a id="echolink"></a>

La page **Echolink** liste des différentes configurations Echolink enregistrées. Par défaut, le nom de la configuration, le Call et l'adresse du serveur sont visibles dans la liste. Les configurations Echolink seront disponibles directement dans le menu déroulant de la page <a href="#accueil">Accueil</a>

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Echolink.png)

## Créer un nouvelle configuration

A l'aide de ce formulaire, vous pouvez enregistrer une nouvelle configuration Echolink. 

* **Nom du link**: Nom de la configuration. Ce nom sera utilisé dans le menu déroulant de la page d'accueil.
* **Annonce vocale**: Fournissez un fichier son, au format .wav, qui sera joué lors de l'activation de la configuration Echolink.
* **Adresse du serveur**: L'adresse internet du serveur Echolink.
* **Nombre de connexion maximum**: Le nombre de link pouvant se connecter simultanément.
* **Indicatif**: Le Call du link Echolink.
* **Mot de passe**: Mot de passe associé au Call.
* **Nom du Sysop**: Nom du responsable technique du link.
* **Emplacement géographique**: L'emplacement géographique du link.
* **Description**: Une description simple du link.

## Profil Radio <a id="radio"></a>

Cette vue affiche les différentes configurations radio préenregistrée. Pour rendre active une configuration radio, cliquez simplement sur "Appliquer".
Si vous utilisez un Spotnik Delta, équipé d'un module SA818, la configuration est appliquée aussi au niveau du module.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Radio.png)

## Wifi <a id="wifi"></a>

La page **Wifi** affiche la liste de tous les points d'accès à portée. Vous pouvez configurer plusieurs points d'accès. Le wifi de chez vous et votre portable par exemple.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Wifi.png)

## Mise à jour <a id="update"></a>

A l'aide de la page **Mise à jour**, vous avez la possibilité de mettre à jour l'application. Vous pouvez aussi, si vous le voulez, télécharger les pré versions avant qu'elles soient officiellement disponibles.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Update.png)