# Guide d'installation
*Toujours mettre à jour le système avant d'installer les paquets*
```
apt update -y && apt upgrade -y 
```
* Installer tous les paquets et dépendances requis avec les commandes suivantes:
```
apt-get -y install build-essential wget libssl-dev libncurses5-dev nano \
    libnewt-dev libxml2-dev uuid-dev \
    libsqlite3-dev libjansson-dev  \
    subversion
```
* Télécharger l'archive astérisque avec la commande wget suivante:
```
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-15-current.tar.gz
```
* Une fois le téléchargement terminé, extrayez le fichier asterisk-15-current.tar.gz en tapant la commande suivante:
```
tar -xzvf asterisk-15-current.tar.gz
```
* Une fois que l'archive asterisk est extraite, accédez au répertoire asterisk-15.5.0 avec:
```
cd asterisk-15.*/
```
* Installer toutes les dépendances manquantes à l'aide du script:
```
./contrib/scripts/get_mp3_source.sh 
```
* Lancer la configuration de base avec:
```
./configure 
```
* Il est possible de choisir les options en interface graphique mais dans ce cas ci nous les sélectionnons directement avec:
```
make menuselect.makeopts && \
menuselect/menuselect \
--enable CORE-SOUNDS-FR-ULAW \
--enable MOH-OPSOUND-ULAW \
--enable EXTRA-SOUNDS-FR-ULAW \
menuselect.makeopts 
```  
* Une fois la configuration terminée, démarrez le processus de compilation en utilisant la commande make en tapant:
```
make && make install  && make samples && make config
```
* Pour vérifier que asterisk est bien installé, taper les commandes:
```
systemctl start asterisk
systemctl status asterisk
```
*et voir*
```
asterisk.service - LSB: Asterisk PBX
   Loaded: loaded (/etc/init.d/asterisk; bad; vendor preset: enabled)
   Active: active (running) since Wed 2018-07-18 03:36:23 CDT; 5s ago
     Docs: man:systemd-sysv-generator(8)
  Process: 15427 ExecStart=/etc/init.d/asterisk start (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/asterisk.service
           └─15440 /usr/sbin/asterisk
```
Voici un exemple venant de notre Dockerfile qui illustre l'installation de asterisk au complet
```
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