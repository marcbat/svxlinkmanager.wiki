Désactiver le WIFI 

nano /etc/modprobe.d/blacklist.conf

Ajouter ces lignes à la fin du fichier et sauver (CTRL X)

# Wifi
blacklist xradio_wlan
blacklist mac80211
blacklist cfg80211