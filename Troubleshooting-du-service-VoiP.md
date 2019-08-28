comment troubleshooter le service en cas de défaillance (fichier de logs, outils de debugging, ...)

# Guide de résolution de problème
>les étapes basiques : repérer l'erreur, la copier-coller sur l'Internet, comprendre ce qui génère l'erreur pour pouvoir enfin corriger.

* Pour rappel, Asterisk ne prend en compte vos modifications qu'après avoir été relancé.
    * Il est possible d'ouvrir la console en tapant `asterisk -r` et voir les utilisateurs en tapant `sip show users` ou les utilisateurs iax en tapant: `iax2 show peers` et enfin voir les infos qui transite sur le serveur.
* Vérifier que le contexte spécifié pour un utilisateur soit bien configuré.
* En cas de problème lors de tests de fonctionnalités via les softphones, bien vérifier qu'il n'y a pas d'erreur syntaxique.
* Après avoir créer un conteneur, il se peut que l'on n'arrive pas à connecter les softphones. La première réaction, pourrait être d'aller voir l'adresse IP du conteneur. Mais cela ne semble pas avoir d'incidence.  Une autre action serait de taper: `netstat -nap | grep asterisk` et voir si les ports qui sont en écoute sont bien les ports correspondants à docker ou encore taper: `docker run --name atseriskco -it -p 5060:5060 asteriskimg /bin/bash` pour "rentrer" dans le conteneur, vérifier les configurations et les connexions.




## Sources
Les liens vers nos ressources se trouvent tous dans ce [rapport](lien vers rapport??).