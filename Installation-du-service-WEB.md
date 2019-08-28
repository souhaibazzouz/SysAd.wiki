# Guide d'installation
*Toujours mettre à jour le système avant d'installer les paquets*
```
apt update -y && apt upgrade -y 
```
* Installer tous les paquets et dépendances requis avec les commandes suivantes:
```
apt update && apt upgrade -y && DEBIAN_FRONTEND=noninteractive apt install -y apache2 php php-mysql nano 