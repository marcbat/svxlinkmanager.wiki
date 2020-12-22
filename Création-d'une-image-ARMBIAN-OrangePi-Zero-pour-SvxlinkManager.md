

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

### Au premier login plusieurs action vous sont demandées :
* Choix d’un nouveau mot de passe root 
* Choisissez vos « locales » > fr_CH.UTF-8 pour la suisse romande
* [Optionnel] Configurez un autre utilisateur > Ctrl-C pour annuler

Extension du système de fichier si nécessaire (à documenter)
[https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/](https://saputra.org/threads/how-to-extend-an-ext4-partition-on-debian-using-parted-and-resize2fs-solved.94/)

## Installation des packages et mise à jour de l'OS

Lancer les commandes suivantes :

`apt-get update` (pour mettre à jour la liste des packages linux disponible dans la distribution)

`apt-get install svxlink-server alsa-firmware-loaders alsa-oss  alsa-tools-gui  alsa-tools  alsa-utils  alsamixergui svxlink-server wget libzita-alsa-pcmi0 zita-alsa-pcmi-utils` (installation de divers packages nécessaires)

`apt-get install mc mlocate` (installation de divers packages utils)

`apt-get upgrade` (pour mettre à jour les packages présents sur la distribution)

Désactiver le démarrage automatique de svxlink-server :

`systemctl disable svxlink`


## Configuration OS nécessaire pour la carte SA818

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

`armbian-config` > entrer dans "System" > "Hardware" > selectioner les options analog-codec, uart2, usbhost2, usbhost3, (wl-gpio ajouté nat pour test le 22.12.2020)
`reboot`

**Après le reboot, pour vérifier si la carte SA818 est bien configurer il faut lancer la commande suivante :**

`readlink /sys/dev/char/4\:66/device/driver`

Le retour doit être :

`../../../../bus/platform/drivers/**dw-apb-uart**`


# Installer SvxlinkManager

**Télécharger le script d'installation :**

wget du script updater de la version courante

**Rendre le script téléchargé executable :**

`chmod 755` 

**lancer le script téléchargé :**

`./script.sh download`

`./script.sh update`

Les erreurs suivantes sont normales :

cp: cannot stat '/etc/SvxlinkManager.bak/Spotnik.db': No such file or directory

Failed to restart svxlinkmanager.service: Unit svxlinkmanager.service not found

**Configuration de l'application pour quelle se lance en mode service :**

[https://github.com/marcbat/svxlinkmanager/wiki/Installation-du-service-et-suivi-des-logs](https://github.com/marcbat/svxlinkmanager/wiki/Installation-du-service-et-suivi-des-logs)





# Résolution du problème RX hotspot

Le hotstop n’interprète pas le signal envoyé par un tx externe 

Il manque des choses dans le context Default

Voir warning quand on lance svxlink comme ça depuis la nouvelle image :

svxlink --pidfile=/var/run/svxlink.pid --runasuser=root --config=/etc/SvxlinkManager/SvxlinkConfig/svxlink.current

*** WARNING: Calling deprecated TCL event handler addTimerTickSubcriber.
             Use addMinuteTickSubscriber instead
SimplexLogic: Event handler script successfully loaded.
*** WARNING: Calling deprecated TCL event handler addTimerTickSubcriber.
             Use addMinuteTickSubscriber instead
Name.wav file exists!
*** WARNING: Could not find audio clip "activating" in context "Default"

la version svxlink est différante entre la nouvelle et l'ancienne image :

nouvelle SvxLink v1.6.1

ancienne SvxLink v1.7.0

???
root@spotnikv4:~# locate Logic.tcl > ancien spotnik
/etc/SvxlinkManager/SvxlinkConfig/Logic.tcl
/etc/SvxlinkManager.bak/SvxlinkConfig/Logic.tcl
/opt/RRFRaptor/Logic.tcl
/usr/share/svxlink/events.d/Logic.tcl
/usr/share/svxlink/events.d/RepeaterLogic.tcl
/usr/share/svxlink/events.d/SimplexLogic.tcl
/usr/share/svxlink/events.d/local/Logic.tcl
/usr/src/svxlink-19.09.1/src/svxlink/svxlink/Logic.tcl
/usr/src/svxlink-19.09.1/src/svxlink/svxlink/RepeaterLogic.tcl
/usr/src/svxlink-19.09.1/src/svxlink/svxlink/SimplexLogic.tcl
root@spotnikv4:~# nano /usr/share/svxlink/events.d/SimplexLogic.tcl


# Recherches avec Marc 20.12.2020

## pas pertinent
/etc/modprobe.d/alsa.conf
options snd-aloop index=1


/etc/modules-load.d/modules.conf > add snd-aloop

# pertinent
copier le fichier /etc/svxlink/gpio.conf original dans la nouvelle image


