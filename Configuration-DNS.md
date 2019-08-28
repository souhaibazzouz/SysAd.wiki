# Guide de configuration du serveur dns

## [named.conf](https://github.com/souhaib472/SysAd/blob/master/named.conf)
***Ce fichier est le fichier de configuration principal du serveur DNS***
```
  include "/etc/bind/named.conf.options"; 
  include "/etc/bind/named.conf.local";
  include "/etc/bind/named.conf.zones";
```

## [named.conf.options](https://github.com/souhaib472/SysAd/blob/master/named.conf.options)
***Ce fichier contient l'ensemble des options de configuration du serveur DNS.***
```
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	forwarders {
	 	8.8.8.8;
	 	8.8.4.4;
	};

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	dnssec-validation auto;

	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
	
};
```

## [named.conf.default-zones](https://github.com/souhaib472/SysAd/blob/master/named.conf.zones)
***Ce fichier est le fichier de configuration principal du serveur DNS.***
```
view "default" {
	// prime the server with knowledge of the root servers
	zone "." {
		type hint;
		file "/etc/bind/db.root";
	};

	// be authoritative for the localhost forward and reverse zones, and for
	// broadcast zones as per RFC 1912

	zone "localhost" {
		type master;
		file "/etc/bind/db.local";
	};

	zone "127.in-addr.arpa" {
		type master;
		file "/etc/bind/db.127";
	};

	zone "0.in-addr.arpa" {
		type master;
		file "/etc/bind/db.0";
	};

	zone "255.in-addr.arpa" {
		type master;
		file "/etc/bind/db.255";
	};
};
```


## [named.conf.local](https://github.com/souhaib472/SysAd/blob/master/named.conf.local)
***Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.***
```
acl ip_interne { 

	51.77.203.28; 
	51.77.203.31; 
	51.77.203.32;
	localhost;

};

view internal {
	match-clients { ip_interne; };
    recursion yes;
    allow-recursion { ip_interne; };
    zone "azzouz.ephec-ti.be" {
        type master;
        file "/etc/bind/db.local.azzouz.ephec-ti.be";
    };
};

view external {
    match-clients { any; };
    zone "azzouz.ephec-ti.be" {
        type master;
        file "/etc/bind/db.azzouz.ephec-ti.be";
    };
};
```


## [db.azzouz.ephec-ti.be](https://github.com/souhaib472/SysAd/blob/master/db.azzouz.ephec-ti.be)
***RR pour la résolution de noms***
```

$ORIGIN azzouz.ephec-ti.be.
$TTL	3600
azzouz.ephec-ti.be.	IN	SOA	ns.azzouz.ephec-ti.be. he201575@students.ephec.be. (

		         2019031001	; Serial
			 3600		; Refresh
			  600		; Retry
			86400		; Expire
			 600 )	; Negative Cache TTL

@	 IN	 NS 	ns
	IN 	A	 51.77.203.31
	IN      TXT     "v=spf1 include:mail.azzouz.ephec-ti.be ip4:51.77.203.31 -all"
@		                       IN	     MX	 10	 mail
azzouz.ephec-ti.be.      IN      NS      ns.azzouz.ephec-ti.be.
ns.azzouz.ephec-ti.be.   IN      A   51.77.203.31
www.azzouz.ephec-ti.be.  IN      A   51.77.203.31
b2b.azzouz.ephec-ti.be.  IN      A   51.77.203.31
intranet.azzouz.ephec-ti.be.  IN      A   51.77.203.31
mail    	       IN      A   51.77.203.31
sip				IN	A	51.77.203.32
_sip._udp		SRV	0	0	5060	sip
_sip._tcp		SRV 0	0	5060	sip

smtp		                   IN	     CNAME	 mail
pop3		                   IN	     CNAME	 mail
imap		                   IN	     CNAME	 mail

```

