# Installation en service

Pour installer svxlinkmanager en service, il faut déplacer le fichier svxlinkmanager.service dans le dossier /etc/systemd/system.
Puis recharger les services.

`sudo cp /etc/SvxlinkManager/svxlinkmanager.service /etc/systemd/system/svxlinkmanager.service`  
`sudo systemctl daemon-reload`

## Gestion du service

Statut de l'application `sudo systemctl status svxlinkmanager`  
Démarrage du service `sudo systemctl start svxlinkmanager`  
Arrêt du service `sudo systemctl stop svxlinkmanager`  
Activer au démarrage `sudo systemctl enable svxlinkmanager`  
Désactiver au démarrage `sudo systemctl disable svxlinkmanager`

## Lecture des logs

Affichage de logs du plus vieux au plus récent `sudo journalctl -u svxlinkmanager`  
Affichage de logs du plus récent au plus vieux `sudo journalctl -u svxlinkmanager -r`  
Affichage de logs en temps réel `sudo journalctl -u svxlinkmanager -f`  
Filtre par niveau de log `sudo journalctl -u svxlinkmanager -p 4`  
### niveaux de log
* 7: Trace/Debug
* 6: Information
* 4: Warning
* 3: Error
* 2: Critical


