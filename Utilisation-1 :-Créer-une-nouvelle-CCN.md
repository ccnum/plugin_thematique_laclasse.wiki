Afin de créer un nouveau site de CCN, il sera nécessaire de suivre les étapes suivantes :

- [Créer les dossiers sur le serveur](#Créer-les-dossiers-sur-le-serveur)
- [Ajouter un virtualhost correspondant à la nouvelle CCN](#Ajouter-un-virtualhost-correspondant-à-la-nouvelle-CCN)
- [Installation du site sur SPIP](#Installation-du-site-sur-SPIP)
    * [Options de SPIP](#Options-de-SPIP)
- activer module thematique
- ajoiter squelettes ?
- configurer le cas en pompant les configs des autres ccn
- activer gd 2
- champ tirés du cas
nb de serveurs cas auxquels n peut se connecter

comporyement si champ auteur local vide est update via dnnées du cas

comportement update dans tous les cas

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
# Puis activez le nouveau site.
sudo a2ensite ma_nouvelle_CCN.laclasse.com
# Et redémarrez apache.
sudo apache2 service restart
```
# Installation du site sur SPIP

site.ecrire -> suivre processus normal -> attention choix de la base préfixe des tables enscene

## Options de SPIP

https://enscene.laclasse.com/ecrire/?exec=configurer_avancees