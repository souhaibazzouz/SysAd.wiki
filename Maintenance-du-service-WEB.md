# Guide de maintenance
*Toujours mettre à jour le système*

### Ajouter un site web
* Apache recommande de créer un fichier de configuration dans lequel est défini un hôte virtuel pour chaque site ou application web dans le répertoire /etc/apache2/sites-available/. Chaque hôte virtuel peut être appelé en fonction d'un nom de domaine ou sous-domaine, c'est la configuration la plus courante.

* Chaque hôte virtuel ayant son fichier de configuration dédié, pour s'y repérer on peut le nommer par le nom de domaine auquel il correspond, suivi de l'extension .conf. Pour un nom de domaine example.com on créera donc un fichier /etc/apache2/sites-available/example.com.conf. *


example.com.conf

<VirtualHost *:80>

	ServerName example.com

	ServerAlias www.example.com

	DocumentRoot "/var/www/example"

	<Directory "/var/www/example">

		Options +FollowSymLinks

		AllowOverride all

		Require all granted
	</Directory>

	ErrorLog /var/log/apache2/error.example.com.log

	CustomLog /var/log/apache2/access.example.com.log combined

</VirtualHost>