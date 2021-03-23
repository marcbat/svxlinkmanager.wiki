Éditer le fichier suivant :

/etc/modprobe.d/blacklist.conf

Ajouter ces lignes à la fin du fichier et sauver :

`#WIFI`

`blacklist xradio_wlan`

`blacklist mac80211`

`blacklist cfg80211`

Redémarrer l'Orange Pi Zéro
