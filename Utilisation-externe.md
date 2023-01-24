# Utilisation d'une CCN par une entité extérieure

## Note importante

Cette documentation vous explique comment installer une CCN sur un serveur local (système linux). À vous d'adapter le code pour un fonctionnement distant ou dockerisé.

Notez également que nous tentons d'expliquer comment utiliser SPIP4 mais cette dernière version est nouvelle et les travaux et les tests sont en cours pour faire cette migration sereinement. Si vous préférez utilisez SPIP3, vous devrez avoir une version de PHP5)

## Pré-requis

Ce document vous initiera à l'installation d'une ccn. Pour cela il vous faudra l'accès à un serveur Apache ayant également PHP (en version 5 pour SPIP3) et une base de données (SQLite, mySQL ou mariaDB).


Pour notre exemple, si votre serveur apache est bien installé, cette [url](http://localhost/) devrait déjà vous afficher quelque chose (qui ne soit pas un message d'erreur).

## Installation de SPIP

Pour une installation en local, nous baptiserons notre CCN `nouvelle_ccn` qui sera accessible sur `localhost.nouvelle_ccn`
```sh
mkdir /var/www/html/nouvelle_ccn
```
En vous connectant sur [http://localhost/nouvelle_ccn/](http://localhost/nouvelle_ccn/), vous devriez, là encore, avoir une nouvelle réponse ressemblant à ceci :
![apache_ccn](https://user-images.githubusercontent.com/17986933/214244014-5d9567f2-5dc8-462c-acc7-98112a42547f.png)

À présent, téléchargez la version de SPIP que vous désirez (SPIP3 pour le moment).
```sh
// Si vous avez choisi SPIP3 (et avez donc PHP5)
wget https://files.spip.net/spip/archives/spip-v3.2.17.zip
unzip spip-v3.2.17.zip -d /var/www/html/nouvelle_ccn/
rm spip-v3.2.17.zip

// Si vous avez choisi SPIP4
wget https://files.spip.net/spip/dev/spip-master.zip
unzip spip-master.zip -d /var/www/html/nouvelle_ccn/
rm spip-master.zip
```

```sh
// Anticipons les problèmes. SPIP a besoin que lui soient créés certains dossiers qu'il pourra utiliser à sa guise.
mkdir -p /var/www/html/nouvelle_ccn/plugins/auto && chown -R www-data:www-data /var/www/html/nouvelle_ccn/
```

