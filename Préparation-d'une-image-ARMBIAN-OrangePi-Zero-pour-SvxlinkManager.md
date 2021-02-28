

# Télécharger l'image armbian

[https://mirrors.netix.net/armbian/dl/orangepizero/archive/](https://mirrors.netix.net/armbian/dl/orangepizero/archive/)
Image « Orangepizero_bionic_current » (format img.xz compressée)

# Graver l’image sur une carte SD

Certain logiciel permettent de graver l’image tel quel sans la décompresser préalablement
Je vous recommande le logiciel Rufus:
[https://rufus.ie/](https://rufus.ie/)

Une fois la gravure terminée placer la microSD dans l'OrangePi Zero

# Premier démarrage et configuration du Hotspot linux

Une fois l'OrangePi Zero démarré il faut s'y connecter en SSH (avec Putty par exemple)
Le mot de passe « root » par défaut de la distribution est « 1234 »

## Pré-Configuration intégrée à la distribution

### Au premier login plusieurs action vous sont demandées :
* Choix d’un nouveau mot de passe root 
* Choisir le Shell par défaut (Bash)
* [Optionnel] Configurez un autre utilisateur > Ctrl-C pour annuler



Extension du système de fichier si nécessaire (à documenter)
[https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/](https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/)

## Installation des package, mise à jour de l'OS et customization


Lancer les commandes suivantes :

`apt-get update` (pour mettre à jour la liste des packages linux disponible dans la distribution)

`apt-get install svxlink-server alsa-firmware-loaders alsa-oss  alsa-tools-gui  alsa-tools  alsa-utils  alsamixergui wget libzita-alsa-pcmi0 zita-alsa-pcmi-utils mc mlocate` (installation de divers packages nécessaires)

`apt-get upgrade` (pour mettre à jour les packages présents sur la distribution)

Désactiver le démarrage automatique de svxlink-server :

`systemctl disable svxlink`

**Copier les sons svxlink Français : -  À compléter**

Ajouter chemin vers les sons FR

**Copier le fichier Locale.tcl : -  À compléter**

Note pour la doc, déterminer la différence entre le fichier Locale.tcl et local.tcl (déjà présent)


**Définir le hostname du serveur :**

hostnamectl set-hostname SvxlinkManager

Adapter les entrées du fichier /etc/hosts (changer les entrées orangepizero par SvxlinkManager)

**Configurer le timezone (europe/zurich) :**

`dpkg-reconfigure tzdata`

**Configurer les locales (fr.FR.UTF8) :**

`locale-gen fr_FR.UTF-8`

`update-locale LANG=fr_FR.UTF-8`

### Configuration OS nécessaire pour la carte SA818 et la carte son

Afin que la carte SA818 soit vue correctement par SvxlinkManager il faut effectuer les configurations suivantes :

**Ajouter les entrées suivantes au fichier /etc/rc.local (avant la ligne "exit 0" :**

#Voie radio1 7 = ptt / 10 = squelch

echo "7" > /sys/class/gpio/export

sleep 1

echo out > /sys/class/gpio/gpio7/direction

echo "10" > /sys/class/gpio/export

sleep 1

echo in > /sys/class/gpio/gpio10/direction

#Voie radio2 6 = ptt / 2 = squelch

echo "6" > /sys/class/gpio/export

sleep 1

echo out > /sys/class/gpio/gpio6/direction

echo "2" > /sys/class/gpio/export

sleep 1

echo in > /sys/class/gpio/gpio2/direction

**Lancer et faire la configuration suivante :**

`armbian-config` > entrer dans "System" > "Hardware" > selectioner les options analog-codec, uart2, usbhost2, usbhost3

`reboot`

**Après le reboot, pour vérifier si la carte SA818 est bien configurer il faut lancer la commande suivante :**

`readlink /sys/dev/char/4\:66/device/driver`

Le retour doit être :

`../../../../bus/platform/drivers/**dw-apb-uart**`

**Lancer l'utilitaire alsamixer pour régler la carte son**

![](https://raw.githubusercontent.com/wiki/marcbat/svxlinkmanager/images/AlsaParam.png)


**Modifier le banner de login SSH :**

/etc/update-motd.d/10-armbian-header

Remplacer :

`TERM=linux toilet -f standard -F metal $(echo $BOARD_NAME | sed 's/Orange Pi/OPi/' | sed 's/NanoPi/NPi/' | sed 's/Banana Pi/BPi/')`

Par : 

`TERM=linux toilet -f standard -F metal $(echo SvxlinkManager)`

**Créer le fichier temoin de l'image :**

/etc/SvMa

13.02.2021 Version 1.0.0 - Mise en place nouvelle image

17.02.2021 Version 1.1.0 - Diverses corrections - set timezone, hostname, locales + add svxlink sounds + change default password


# Installer SvxlinkManager

**Télécharger le script d'installation :**

wget du script update de la version courante

**Rendre le script téléchargé exécutable :**

`chmod 755` 

**lancer le script téléchargé :**

`./script.sh download`

`./script.sh update`

Les erreurs suivantes sont normales :

cp: cannot stat '/etc/SvxlinkManager.bak/Spotnik.db': No such file or directory

Failed to restart svxlinkmanager.service: Unit svxlinkmanager.service not found

**Configuration de l'application pour quelle se lance en mode service :**

[https://github.com/marcbat/svxlinkmanager/wiki/Installation-du-service-et-suivi-des-logs](https://github.com/marcbat/svxlinkmanager/wiki/Installation-du-service-et-suivi-des-logs)

# Avant l'étape de création de l'image

s'assurer que la base de données est bien initialisée de manière générique (stop service, del db, start service

`history -c` pour effacer l'historique des commandes bash

Clean des fichiers téléchargés pendant la création de l'image

# Créer le fichier img (en cours de rédaction) :

**Création du fichier img**

Depuis une distribution linux (par exemple ubuntu)

Brancher la carte SD préalablement préparée.

(Commande à adapter en fonction du nom de device de la carte SD).

`dd if=/dev/sdb conv=sync,noerror bs=64k of=/root/disk.img status=progress`

zip /root/disk.img

Récupérer le fichier zip créé.
