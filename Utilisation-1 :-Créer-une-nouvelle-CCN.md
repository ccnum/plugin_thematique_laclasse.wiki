Afin de créer un nouveau site de CCN, il sera nécessaire de suivre les étapes suivantes :

- [Créer les dossiers sur le serveur](#Créer-les-dossiers-sur-le-serveur)
- [Ajouter un virtualhost correspondant à la nouvelle CCN](#Ajouter-un-virtualhost-correspondant-à-la-nouvelle-CCN)
- [Activez les DNS](#activez-les-dns)
- [Installation du site sur SPIP](#Installation-du-site-sur-SPIP)
    * [Installation des modules](#Installation-des-modules)
    * [Options de SPIP](#Options-de-SPIP)
- [Préparer la première année](#Préparer-la-première-année)

# Créer les dossiers sur le serveur

```bash
# Connectez-vous sur le serveur.
ssh votre_utilisateur@www0.erasme.org
# Déplacez-vous dans le répertoire contenant les sites des CCN.
cd ~/thematiques.laclasse.com/www/sites
# Créez-y le dossier correspondant à votre nouvelle CCN.
mkdir ma_nouvelle_CCN.laclasse.com

# Créez en outre les dossiers suivants
cd ma_nouvelle_CCN.laclasse.com
mkdir IMG config local tmp
```
# Ajouter un virtualhost correspondant à la nouvelle CCN

Ouvrez le fichier de configuration apache des CCN.

```bash
nano /etc/apache2/sites-available/thematiques.laclasse.com.conf
```

Ajoutez la ligne suivante à deux endroits du fichier :

- au port 80 :
```text
<VirtualHost *:80>
    [...]
    ServerAlias ma_nouvelle_CCN.laclasse.com
```

- au port 443 :
```text
<IfModule mod_ssl.c>
    <VirtualHost *:443>
        [...]
        ServerAlias ma_nouvelle_CCN.laclasse.com
```

Sauvegardez le fichier et quittez l'éditeur.

```bash
# Testez le bon ordre du fichier.
apachectl -t
# Et redémarrez apache.
sudo service apache2 reload
```

# Activez les DNS

Cette étape diffère en fonction du contexte. -> voir avec Daniel


# Installation du site sur SPIP

[Téléchargez le script d'installation de spip](https://www.spip.net/spip-dev/INSTALL/spip_loader.php) et placez-le à la base commune de la ferme à SPIP `~/thematiques.laclasse.com/www`.

Ouvrez l'url correspondant à votre ***ma_nouvelle_CCN.laclasse.com/ecrire*** . Suivez simplement les étapes d'installation. Seule subtilité, lors du choix du préfixe des tables de la base de données, mettez simplement le nom de la CCN, _ma_nouvelle_CCN_ .

## Installation des modules

Une fois l'installation terminée, allez à la page ***https://ma_nouvelle_CCN.laclasse.com/ecrire/?exec=admin_plugin&voir=inactif***. Et activez le module _Thematiques_ le plus récent, cela devrait également installer quelques dépendances.

![alt text](https://photos.erasme.org/images/2019/09/25/spip_installation_06_activer_module_thematique.png "Activation du module Thématiques")

## Options de SPIP

Il ne reste plus qu'à calibrer la CCN.

### Régler les tailles d'images

Allez à https://ma_nouvelle_CCN.laclasse.com/ecrire/?exec=configurer_avancees .

![alt text](https://photos.erasme.org/images/2019/09/25/spip_installation_11_reglage_des_images_.png "Passage du traitement des images en GD2")

### Régler le _Central Authentication Service_

Dans la page des modules, modifiez les paramètres du CAS (https://ma_nouvelle_CCN.laclasse.com/ecrire/?exec=configurer_cicas) afin qu'ils correspondent à l'image ci-dessous :

![alt text](https://photos.erasme.org/images/2019/09/25/spip_installation_12_reglage_primitif_du_cas.png "Premier réglage du CAS.")

Pour plus d'informations sur les paramètres ci-dessus, reportez-vous à la [page des informations générales](https://github.com/ccnum/plugin_thematique_laclasse/wiki/Utilisation-:-Informations-g%C3%A9n%C3%A9rales#CAS).

Puis, dans la page de configuration générale des options du CAS (https://ma_nouvelle_CCN.laclasse.com/ecrire/?exec=cicas_config), vérifiez la présence des données suivantes :

![alt text](https://photos.erasme.org/images/2019/09/25/spip_installation_13_reglage_primitif_du_cas.png "Réglages généraux du CAS.")

```text
laclasse = ent
LaclassePrenom = nom
LaclasseNom = nom
ENTPersonRoles = ent_statut
MailAdressePrincipal = email
```

Une dernière chose très importante (mais sur laquelle vous n'aurez pas forcément la main) consiste à autoriser la CCN dans le CAS lui-même. Demandez au sysadmin qui en a la charge (Daniel en l'occurence).

Voilà, il ne vous restera plus qu'à importer des données, créer des rubriques.

# Préparer la première année

Créez vos premières rubriques pour permettre un début de fonctionnement.

- `racine -> 2020` (remplacez le numéro de l'année par celle qui vous correspond)
- `racine -> 2020 -> Consignes` (rubrique avec un mot-clef `consignes` provenant du groupe de mot-clef `Contenus`)
- `racine -> 2020 -> Travail des classes` (rubrique avec un mot-clef `travail_en_cours` provenant du groupe de mot-clef `Contenus`)
