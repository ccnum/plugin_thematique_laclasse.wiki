### Structure de rubriques type dans le backoffice
- Blog Projet 
- Blog Pédagogique 
- Contenu éditorial 
- Agora 
- Espace ressources 
    - Intervenant/thématique 1 
    - Intervenant/thématique 2 

- 2016 
    - Travail en cours 
        - Classe 1 
        - Classe 2 

    - Consignes 
        - Auteur 

### Nouveau Projet
- Installer SPIP 
- Installer et activer les plugins utiles par  
    - Configuration &gt; Gestion des plugins &gt; Inactifs &gt; Non Verrouillés 
        - Thématiques qui tire automatiquement  
            - CICAS 
            - notifications 
            - saisies 
            - crayons 
            - @socialtags 

        - Si nécessaire 
            - Notations 
            - Ajouter test type #PLUGINS{notation} 

    - [Configurer le site](https://docs.google.com/document/d/1dFKoUATlZ3OWvexhs_ijZlR5mV8qvuinGwfD-SrRiaE/edit#heading=h.fmorejqsokuc) 

- Créer les listes de diffusion 

### Nouvelle année

- Archiver les contenus Travail en cours et Consignes 
- Créer les nouvelles rubriques  
    - Dans Travail en cours 
    - Dans Consignes(avec les mots clefs) 
    - Dans espace ressources (avec les mots clefs) 

- Nouveaux participants 
    - Créer les rubriques de classes dans Travail en cours 
    - Créer les auteurs avec première connexion depuis laclasse 
    - Attribuer les droits 

- Ajouter des fonds d’écran dans la rubrique avec le mot-clef images_background 
- Ajouter la trame de publication dans blog_public 
- Désactiver / réactiver les annonces éditoriales 
  

### Formation

- [Support](https://docs.google.com/presentation/d/1hK9qr7E22DaPKFvMsFfrOQGaLkOcrPSc7LCDFR0PSbg/edit#slide=id.p) 
  

### Sites de test
- [http://th2.laclasse.com/](http://th2.laclasse.com/) 
- [http://th2.laclasse.com/ecrire](http://th2.laclasse.com/ecrire) 

  
### Activer un site thématique après installation de SPIP (détaillé)

### 

- Configuration
    - Contenu du site 
        - Titre du site (à faire manuellement)
        - Documents joints &gt; Activer 
            - Rubriques (version 2.4.0) 

    - Fonctions avancées 
        - Activer GD2 (version 2.4.0) 
        - Optimisation et compression : HTML, JS, CSS (google compresseur) (version 2.4.0) 

    - Interactivité 
        - Envoi de mail automatique &gt; Renseigner la liste (à faire manuellement)
        - Accepter l’inscription de visiteurs (version 2.4.0) 

    - Forums 
        - Forum sur inscription (version 2.4.0) 
        - Documents joints : gif, jpg, png, mp3, pdf (version 2.4.0) 

    - Configurer les URLs 
        - URLs simples  (version 2.4.0) 

- Création de la structure de données 
    - Rubriques avec les mot-clefs  (version 2.4.0) 
        - Travail des classes (travail_en_cours) 
        - Consignes (consignes) (&gt; Nom de l’intervenant (consignes)) (à faire manuellement)
        - Bibliothèque (ressources) 
        - Blog public (blogs) 
        - Blog privé (evenements) 
        - Contenu editorial (images_background) 
        - Discuter avec (agora) 

    - [Auteurs](http://aqueduc.laclasse.com/ecrire/?exec=mot&id_mot=6) (à faire manuellement)
        - [Cré](http://aqueduc.laclasse.com/ecrire/?exec=mot&id_mot=6)er après authentification CAS 
        - Attribuer les droits 

    - Fond d’écran 
    - Logos 
    - Syndication contenus généraux 

- Configuration des plugins 
    - Socialtags 
        - Squelettes &gt; Socialtags 
        - Activer et renseigner .reseaux dans le champ CSS (pourrait être automatisé) 

    - Notifications 

### Configuration du plugin cas thématiques

### 

- Configuration &gt; Gestion des plugins &gt; Cicas 
    - Définir le nombre de serveurs CAS 
    - Si laclasse ajouter dans titre cuid list 
        - laclasseEmail 

    - Cocher update_auteur_vide 

- Configuration &gt; Configurer CAS (SSO) 
    - Mode authentification : SPIP ou CAS 
    - Saisir les informations du/des serveurs CAS (le premier est le CAS par défaut) 
    - La sélection “créer statut” active la création à la volée des auteurs CAS selon le statut auteur défini 
    - La zone de texte attributs associent les attributs CAS aux champs auteurs : “attribut_cas = champ_auteur” (si plusieurs attributs sont associés à un champ auteur ils sont concaténés) 

- titre cicas attributes 
    - Configure l’association entre les attributs passés par CAS et le provisionning des champs auteur SPIP 
    - Systématique : laclasse = ent 
    - Spécifique : LaclassePrenom = nom 
    - Pour Laclasse 
        - laclasse = ent 
        - LaclassePrenom = nom 
        - LaclasseNom = nom 
        - LaclasseProfil = ent_statut 
        - LaclasseEmail = email