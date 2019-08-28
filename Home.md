# Bienvenue sur le wiki du projet d'administration réseau !

Je suis étudiant en technologie de l'informatique à l'Ecole Pratiques des Hautes études commerciales et mon but est de mettre à disposition des services pour une entreprise.

Les services implémentés sont: 
>* WEB  
>* DNS  
>* VoiP

Souhaïb AZZOUZ

## Prérequis:
>Ouvrir un terminal car toutes instructions écrites dans des `blocs` sont à coller dans le terminal avec les permissions sudo.
>Veillez bien à avoir une connexion à l'Internet.

## Mode d'emploi 
Pour se faire j'ai lié mon compte github à mon compte dockerhub, donc nos images se montent automatiquement.
Pour récupérer l'image il suffit de faire : 
```
sudo docker pull souhaib472/adminsys

```
Une fois l'images téléchargée il faut pouvoir démarrer le container :
```
sudo docker run --name dnsContainer -d -it -p 53:53/tcp -p 53:53/udp hymedboussaklatan/dns2
```
Toujours vérifier si l'image est up :
```
sudo docker ps -a
```

## Liens 

>[Service DNS](https://github.com/souhaib472/SysAd/wiki/Service-DNS)
>>* [Installation](https://github.com/souhaib472/SysAd/wiki/Installation-du-service-DNS)  
>>* [Configuration](https://github.com/souhaib472/SysAd/wiki/Configuration-DNS)  
>>* [Maintenance]()  
>>* [Validation]()  
>>* [Troubleshooting]()  

>[Service Web]()
>>* [Installation](https://github.com/souhaib472/SysAd/wiki/Installation-du-service-WEB)  
>>* [Configuration]()  
>>* [Maintenance]()  
>>* [Validation]()  
>>* [Troubleshooting]()  

>[Service VoIP]()  
>>* [Installation](https://github.com/souhaib472/SysAd/wiki/Installation-du-service-VoiP)  
>>* [Configuration]()  
>>* [Maintenance]()  
>>* [Validation]()  
>>* [Troubleshooting](https://github.com/souhaib472/SysAd/wiki/Troubleshooting-du-service-VoiP)  



