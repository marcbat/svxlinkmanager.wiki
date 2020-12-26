# Documentation

<ul>
<li><a href="#accueil">Accueil</a></li>
<li><a href="#salons">Salons</a></li>
</ul>

# Accueil <a id="accueil"></a>

La page d'accueil de SvxlinkManager vous permet de choisir le reflector ou la configuration Echolink à laquelle se connecter. Elle liste la totalité des « Salons » Svxlink et Echolink configurés.

Vous pouvez également vous déconnecter totalement de Svxlink.

Sur cette page, vous pouvez suivre l’activité du salon courant.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/Accueil.png)

1.	Le call de la station en émission
2.	La liste des Salons et Echolink configurés
3.	La liste des nœuds ou stations connectés au salon courant

# Salons <a id="salons"></a>

Sur la page Salons, vous pourrez liste, ajouter et modifier les connexions au Svxlink reflector.

## Voir les salons

![](https://github.com/marcbat/svxlinkmanager/wiki/images/SalonListe.png)

Sur cette première vue s'affiche un résumé des salons configurés.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/HomeIcon.png) Indique le salon par défaut.

![](https://github.com/marcbat/svxlinkmanager/wiki/images/TimerIcon.png) Indique que le salon est temporisé. Il retournera au salon par défaut après une période d'inactivité de 3 minutes. Par inactivité, il faut comprendre: aucun noeud n'est passé en émission.

## Créer un salon

![](https://github.com/marcbat/svxlinkmanager/wiki/images/SalonCreate.png)

Dans cette vue, vous pourrez indiquer la configuration d'un nouveau Svxlink reflector.

* **Nom du salon**: Le nom du salon s'afficher dans le menu déroulant de la page d'accueil. Choisissez un nom unique pour vous retrouver plus facilement.
* **Annonce vocale**: Fournissez un fichier son, au format .wav, qui sera joué lors de la connexion au Svxlink reflector.
* **Adresse du reflector**: L'adresse internet, sans le port, du Svxlink reflector.
* **Port**: Le port sur lequel est exposé le Svxlink reflector. En général, il s'agit du port 5300.
* **Indicatif annoncé**: Il s'agit de l'indicatif qui sera annoncé vocalement, à interval régulier, par svxlink.
* **Utilisateur svxlinkreflector**: Le nom d'utilisateur qui sera utilisé pour vous connecter au Svxlink reflector. C'est aussi le nom qui s'affichera sur la page d'accueil dans la liste des noeuds connectés. 
* **Mot de passe**: Le mot de passe utilisé pour vous connecter au Svxlink reflector. Il sera utilisé en combinaison avec l'utilisateur Svxlink reflector.
* **Salon par défaut**: Si coché, ce salon sera celui vers lequel reviendront les salons temporisés.
* **Temporisé**: Si coché, le salon basculera automatiquement vers le salon par défaut si aucun noeud ne passe en émission durant 3 minutes. 