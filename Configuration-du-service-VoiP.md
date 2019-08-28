# Guide de configuration du serveur asterisk
## Prérequis
* ***En faisant le make sample lors de l'installation, les fichiers se sont remplis de commentaire très utiles que nous conseillons vivement de lire mais pour faciliter la configuration il est recommandé de renomer les fichiers_originaux en fichier_backup en tapant : `mv chemin/vers/fichier_original chemin/vers/fichier_backup`***

* ***Lancer la console asterisk en tapant `asterisk -r` puis taper `reload` après avoir modifié les configurations. Cela est indispensable pour que asterisk prenne les modifications et non les fichiers par défaut***

## [sip.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/sip.conf)
***Ce fichier défini des configuration basique que nous avons quasi toute laissée par défaut***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/sip.conf`
```
[general]
context=public                  ; Contexte par défaut pour les appels entrants. 
language=fr                     ;Langue par defaut
allowoverlap=no                 ; Désactiver la prise en charge de la numérotation par chevauchement. 
udpbindaddr=0.0.0.0             ; Adresse IP à laquelle le socket d’écoute UDP doit être lié (0.0.0.0 à toutes les interfaces)
tcpenable=no                    ; Activer le serveur pour les connexions TCP entrantes (par défaut, non)
tcpbindaddr=0.0.0.0             ; Adresse IP à laquelle le serveur TCP doit se lier (0.0.0.0 à toutes les interfaces)
transport=udp                   ; Définition des transports par défaut.
srvlookup=yes                   ; Activer les recherches DNS SRV sur les appels sortants
videosupport=yes                ;supporte les vidéos
```
## [users.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/users.conf)
***Ce fichier est utile à définir des utilisateurs***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/users.conf`

Configuration basique des fonctionnalités accessible aux utilisateurs:
```
callwaiting = yes
threewaycalling = yes
callwaitingcallerid = yes
transfer = yes
canpark = yes
cancallforward = yes
callreturn = yes
callgroup = 1
pickupgroup = 1
```
Il est possible de créer un configuration commune à tous les utilisateurs en ajoutant (!) après les [] ce qui signifie que les paramètres spécifié ici seront appliqué aux contexte qui ajoutent (template) après les [].
Par exemple : 
```
[template](!)
type=friend
host=dynamic
dtmfmode=rfc2833
;désactiver les codec pour activer seulement ceux dont on a besoin
disallow=all
allow=ulaw
```
La configuration de chaque utilisateur se fait sous le format : 
>[numero_a_taper_pour_joindre_l’utilisateur](config commune)

Suivi des options nécessaire à la définition de l'utilisateur.

Par exemple:
``` 
[100](template)
fullname = directeur    
username = directeur 
;mot de passe a entrer sur le softphone pour y acceder
secret=secret 
mailbox = 100
;contexte vers lequel l’appel sera dirigé. L’appel va declencher des instructions specifique au numero composé
context = direction
```
## [extensions.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/extensions.conf)
***Ce fichier défini des configuration du comportement des connexions via le serveur asterisk***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/extensions.conf`

Voici les paramètres par défaut : 
```
;contexte par defaut
[general]
static=yes
writeprotect=no
clearglobalvars=no
```
Ensuite il s'agit de définir les contextes et les extensions qui vont être écris sous cette forme:
>[nom_du_contexte_spécifié_dans_users.conf]

>exten => extension_de_l’utilisateur_appelé, priorité, action(parametres_action)

Exemple:
```
[direction]
exten => 105,1,Dial(SIP/${EXTEN},40, tT) ; le paramètre tT permet de transferer un appel vers une autre extension
exten=>105,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 105,3,Hangup()
```
Extension a appeler pour accéder a ses voicemail:
```
exten=>123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)
exten=>123,2,Hangup()
```
Si un utilisateur de ce contexte appelle une extension de 3 chiffre commençant par 2 il pourra se connecter aux utilisateurs du contexte compta:
```
exten => _2XX,1,Goto(compta,${EXTEN},1)
```
Théoriquement si un utilisateur de ce contexte appelle un numero entre 500 et 899 il pourra se connecter aux utilisateurs du contexte interco-ast-1 qui est un contexte specifique à l’entreprise avec laquelle on fusionne:
```
exten => _[5-8]XX,1,Goto(interco-ast-1,${EXTEN},1)
```
Tous les postes de ce contexte sonnent en même temps et partage une voicemail:
```
exten => 200,1,Dial(SIP/200&SIP/201&SIP/202,40)
exten=>200,2,VoiceMail(120@VoiceMail&121@VoiceMail&122@VoiceMail)
```

## [voicemail.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/voicemail.conf)
***Ce fichier défini les configuration de la messagerie vocale***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/voicemail.conf`
Voici les paramètres généraux que nous avons principalement laissé par défaut:
```
[general]
format=wav49|gsm|wav
; De qui la notification par courrier électronique doit-elle sembler provenir?
serveremail=asterisk
; Le courrier électronique doit-il contenir le message vocal en pièce jointe?
attach=yes
skipms=3000
; Combien de secondes de silence avant de terminer l'enregistrement
maxsilence=10
; Seuil de silence
silencethreshold=128
; Nombre maximum de tentatives de connexion infructueuses
maxlogins=3
; format par défaut
emaildateformat=%A, %B %d, %Y at %r
pagerdateformat=%A, %B %d, %Y at %r
; Permettre à l'utilisateur de composer et d'envoyer un message vocal à l'intérieur de                 
; VoiceMailMain() [option 5 du menu avancé de la voicemail].
sendvoicemail=yes 
```
Pour créer une boite voicemail il faut définir un contexte comme pour les extensions (d'ailleurs le contexte défini ici est utile aux extensions).
>extensions_possédant_la_boite_vocale=>motdepasse, nom

Par exemple:
```
[voicemail]
100=>1234, directeur
```
## [iax.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/iax.conf)
***Ce fichier défini des configuration du canal qui permettrais une connexion à une autre entreprise***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/iax.conf`

Il s'agit ici de créer notre propre identifiant sip qui sera l'utilisateur enregistré dans l'autre entreprise sous le format
>register => nom:motdepasse@domaine

Par exemple:
```
register => AST-SRV-1:1234@51.77.141.187

```
Tout comme pour users.conf, il s'agit de définir l'utilisateur (distant dans ce cas):
```
[AST-SRV-1]
type=friend
host=dynamic
trunk=yes
secret=1234
context=interco-ast-2
qualify=yes
```

## [Dockerfile](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/voip/Dockerfile)
***Ce fichier défini les instructions utiles à la création d'une image en vue de créer un conteneur docker***
>Pour les non-initiés à docker, il s'agit ici de condenser tout notre travail pour qu'il soit indépendant de nos machines. Nous sommes dans une dynamique "devsOps" en nous souciant de la production du produit développé.

* Pour créer ce fichier, il suffit d'entrer la commande: `nano Dockerfile`

*Il s'agit ici de rentrer toute les commandes utiles (donc un minimum) à la réalisation de notre travail puis les exécuter via des commandes spécifiques telles que:*

* FROM: permet de se servir d'une image de système d'exploitation qui sera le système sur lequel nous allons installer notre serveur

```
FROM ubuntu:latest
```

* RUN: permet d’exécuter des commandes comme si on les entrait dans un terminal

``` 
    téléchargement des mises à jour, des dépendances, de asterisk, et config de prérequis
    RUN apt update -y && apt upgrade -y &&  \
    DEBIAN_FRONTEND=noninteractive apt-get -y install build-essential wget libssl-dev libncurses5-dev nano \
    libnewt-dev libxml2-dev uuid-dev \
    libsqlite3-dev libjansson-dev  \
    subversion && \
    wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-15-current.tar.gz && \
    tar -xzvf asterisk-15-current.tar.gz &&  \
    cd asterisk-15.*/  && \
    ./contrib/scripts/get_mp3_source.sh && \
    ./configure && \
    make menuselect.makeopts && \
    menuselect/menuselect \
    --enable CORE-SOUNDS-FR-ULAW \
    --enable MOH-OPSOUND-ULAW \
    --enable EXTRA-SOUNDS-FR-ULAW \
    menuselect.makeopts && \
    make && make install  && make samples && make config && \
    apt-get clean
```
* COPY: permet de copier les fichier en local vers le conteneur pour qu'il remplace les fichiers par défaut.
>Attention le chemin local est relatif au Dockerfile
```
#configuration du comportement des connexions via le serveur
COPY voip/extensions.conf /etc/asterisk/extensions.conf
#configuration pour les canaux SIP Asterisk, pour les appels entrants et sortants.
COPY voip/sip.conf /etc/asterisk/sip.conf
#configuration visant à définir un utilisateur
COPY voip/users.conf /etc/asterisk/users.conf
#configuration de la messagerie vocale
COPY voip/voicemail.conf /etc/asterisk/voicemail.conf
#configuration du canal qui permettrais une connection à une autre entreprise
COPY voip/iax.conf /etc/asterisk/iax.conf
```
* EXPOSE: Permet l'exposition des port udp
```
EXPOSE 5060/udp
EXPOSE 10000-20000/udp
```
* CMD: Similaire a RUN
```
# execute asterisk en tache de fond
CMD asterisk -fvvvvvvvvvr
```