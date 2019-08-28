## Si au lancement du container il y a l'erreur Exited(1) c'est qu'il y a une erreur dans la configuration
***A ce moment là il faut executer cette commande dans le container et ça affichera toute les erreurs possible dans configuration:***
**/usr/sbin/named -c/etc/bind/named.conf -fg**
