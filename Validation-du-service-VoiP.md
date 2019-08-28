Comment s’assurer qu’il fonctionne (procédure de validation)

# Guide de validation

>**ATTENTION ! SI VOUS UTILISEZ UNE MACHINE VIRTUELLE, PENSEZ À LA CONNECTER EN BRIDGE SUR LE PERIPHERIQUE WIRELESS si vous êtes en wifi**

## *Configuration des softphones*

### Installation
>Trouver un softphone supporté par votre OS. La procédure d'installation est la même que pour n'importe quel autre programme.

Nous avons choisis **mizudroid** pour les appareils **android** car il permet de changer d'utilisateur bien plus facilement et rapidement que **zoiper**. 

Sous **windows**, nous utilisons **x-lite** qui a une bonne réputaion et qui fonctionne sans problème notable. Nous n'avons pas eu besoin de plus mais il en existe d'autre.

### Configuration
**Pour configurer un utilisateur il nous faut 3 infos:**
1. identifiant de l'utilisateur
    * se situe entre [] dans le fichier users.conf
2. l'adresse ip du serveur
    * taper : `ifconfig` dans un terminal *linux* ou `ipconfig` dans un terminal *windows*
    * Repérer l'adresse qui correspond à votre connexion
3. le mot de passe
    * Se situe dans le fichier users.conf après `secret=`

Une fois les infos récupérée, lancer le softphone et entrer les infos dans `account setting` 

### Validation
Il est maintenant possible de composer une extension depuis un softphone vers un autre et tester toutes les fonctionnalités telles que:
* pouvoir communiquer au sein dun meme contexte
* pouvoir communiquer au sein de différents contextes
* restreindre l'acces à une extension 
* rediriger un appel 
* faire sonner plusieurs postes en même temps
* laisser des messages vocaux
* etc.

### Troubleshooting
>**SI VOUS RENCONTREZ DES PROBLEMES LORS DES ETAPES, VEUILLEZ CONSULTER LA PAGE [`TROUBLESHOOTING DU SERVICE VOIP`](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Troubleshooting-du-service-VoIP)**