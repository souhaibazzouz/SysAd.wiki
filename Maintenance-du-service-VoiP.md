# Guide de maintenance
*Toujours mettre à jour le système*
```
apt update -y && apt upgrade -y 
```
## *Mise à jour des configuration*

### Ajouter un utilisateur
* Il est nécessaire de modifier le fichier `users.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/users.conf`
* Attention la définition d'un utilisateur n'est pas suffisante. Il faut penser à modifier`extensions.conf`

Ajouter un utilisateur à la fin du fichier en entrant vos infos à la place de celles en italique sous le format décrit ci dessous:
>[*numero_a_taper_pour_joindre_l’utilisateur*]      (template)

>fullname = *nom_utilisateur*

>username = *nom_utilisateur*

>secret = *mot_de_passe_de_utilisateur*

>mailbox = *numero_de_mailbox*

>context = *contexte_vers_lequel_l’appel_sera_dirigé*

### Modifier le comportement des connexions via le serveur
* Il est nécessaire de modifier le fichier `extensions.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/extensions.conf`

Ajouter un contexte à la fin du fichier en entrant vos infos à la place de celles en italique sous le format décrit ci dessous:
>[*nom_du_contexte_spécifié_dans_users.conf*]

>exten => *extension_de_l’utilisateur_appelé*, *priorité*, *action*(*parametres_action*)


### Modifier les options de boite vocale
* Il est nécessaire de modifier le fichier `voicemail.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/voicemail.conf`

Ajouter une boite vocale à la fin du fichier en entrant vos infos à la place de celles en italique sous le format décrit ci dessous:
>[*nom_de_la_boite_vocale_mentionnée_après_le_@_dans_voiceMailMain()_du_fichier_extensions.conf*]

>*numero_a_taper_pour_joindre_l’utilisateur* => *mot_de_passe*, *nom_utilisateur*


### Modifier le comportement des connexions externe
* Il est nécessaire de modifier le fichier `iax.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/iax.conf`

Dans le contexte `[general]` il est possible de redéfinir l'identifiant sip de notre serveur en entrant vos infos à la place de celles en italique sous le format décrit ci dessous:
>register => *nom*:*motdepasse*@*domaine*

Ajouter un contexte pour la connexion distante à la fin du fichier en entrant vos infos à la place de celles en italique sous le format décrit ci dessous:
>[*nom_du_serveur_distant*]
type=friend
host=dynamic
trunk=yes
secret=*mot_de_passe*
context=*contexte_distant_a_definir_dans_extensions.conf*
qualify=yes