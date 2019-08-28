## [default.conf](https://github.com/souhaib472/SysAd/blob/master/WEB/default.conf)
***Ce fichier est le fichier où est défini le premier VirtualHost.***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec.be
	DocumentRoot /var/www/html
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## [azzouz.ephec-ti.be.conf](https://github.com/souhaib472/SysAd/blob/master/WEB/azzouz.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site www.azzouz.ephec-ti.be***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec-ti.be
	ServerName www.azzouz.ephec-ti.be
	
	DocumentRoot /var/www/azzouz.ephec-ti.be
	Redirect permanent / https://www.azzouz.ephec-ti.be
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201575@students.ephec-ti.be
	ServerName www.azzouz.ephec-ti.be
	DocumentRoot /var/www/azzouz.ephec-ti.be
	
	<Directory "/var/www/azzouz.ephec-ti.be">
		Options -Indexes +FollowSymLinks
		AllowOverride none
		Require all granted
		
	</Directory>
	
	

	ErrorLog ${APACHE_LOG_DIR}/azzouz.ephec-ti.be.error.log
	CustomLog ${APACHE_LOG_DIR}/azzouz.ephec-ti.be.access.log combined
	
</VirtualHost>
```


## [b2b.azzouz.ephec-ti.be.conf](https://github.com/souhaib472/SysAd/blob/master/WEB/b2b.azzouz.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site b2b.azzouz.ephec-ti.be.***
```
<VirtualHost *:80>
	ServerAdmin he201543@students.ephec.be
	ServerName b2b.azzouz.ephec-ti.be
	
	DocumentRoot /var/www/b2b.azzouz.ephec-ti.be
	Redirect permanent / https://b2b.azzouz.ephec-ti.be
	
</VirtualHost>
<VirtualHost *:443>
	ServerAdmin he201575@students.ephec.be
	ServerName b2b.azzouz.ephec-ti.be
	DocumentRoot /var/www/b2b.azzouz.ephec-ti.be
	<Directory "/var/www/b2b.azzouz.ephec-ti.be">
		Options +FollowSymLinks
		AllowOverride all
		Require all granted
	</Directory>
	
</VirtualHost>
```


## [intranet.azzouz.ephec-ti.be.conf](https://github.com/souhaib472/SysAd/blob/master/WEB/intranet.azzouz.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site intranet.azzouz.ephec-ti.be.***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec.be
	ServerName intranet.azzouz.ephec-ti.be
	
	DocumentRoot /var/www/intranet.azzouz.ephec-ti.be
	
	
</VirtualHost>
<VirtualHost *:443>
	ServerAdmin he201543@students.ephec.be
	ServerName intranet.azzouz.ephec-ti.be
	DocumentRoot /var/www/intranet.azzouz.ephec-ti.be
	<Directory "/var/www/intranet.azzouz.ephec-ti.be">
		Options +FollowSymLinks
		AllowOverride all
		Require all granted
	</Directory>
	
</VirtualHost>
```


