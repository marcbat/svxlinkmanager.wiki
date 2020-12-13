

# Télécharger l'image armbian

[https://mirrors.netix.net/armbian/dl/orangepizero/archive/](https://mirrors.netix.net/armbian/dl/orangepizero/archive/)
Image « Orangepizero_buster_current » (préférer l'image au format img.xz car elle est compressée)

# Graver l’image sur une carte SD

Certain logiciel permettent de graver l’image tel quel sans la décompresser préalablement
Je vous recommande le logiciel Rufus:
[https://rufus.ie/](https://rufus.ie/)

Une fois la gravure terminée placer la microSD dans l'OrangePi Zero

# Premier démarrage et configuration du Hotspot linux

Une fois l'OrangePi Zero démarré il faut s'y connecter en SSH (avec Putty par exemple)
Le mot de passe « root » par défaut de la distribution est « 1234 »

## Pré-Configuration intégrée à la distribution

Au premier login plusieurs action vous sont demandées :
* Choix d’un nouveau mot de passe root 
* Choisissez vos « locales » > fr_CH.UTF-8 pour la suisse romande
* [Optionnel] Configurez un autre utilisateur > Ctrl-C pour annuler

Extension du système de fichier si nécessaire (à documenter)
[https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/](https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/)

## Configurations supplémentaires nécessaires

* apt-get update (pour mettre à jour la liste des packages linux disponible dans la distribution)
* apt-get upgrade (pour mettre à jour les packages présents sur la distribution)
* apt-get install svxlink-serveralsa-firmware-loaders alsa-oss  alsa-tools-gui  alsa-tools  alsa-utils  alsamixergui svxlink-server wget libzita-alsa-pcmi0 zita-alsa-pcmi-utils (installation de divers packages nécessaires)
* apt-get install mc mlocate (installation de divers packages utiles)
* reboot

## Configuration OS nécessaire pour la carte SA818

Afin que la carte SA818 soit vue correctement par SvxlinkManager il faut effectuer la configuration suivante :

* armbian-config > entrer dans "System" > "Hardware" > selectioner les options suivantes






