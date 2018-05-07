### 

Le référencement des Bugs et évolutions fonctionnelles est fait ici : [https://github.com/ccnum/plugin_thematique_laclasse/issues](https://github.com/ccnum/plugin_thematique_laclasse/issues)

Liste indicative des chantiers :

- Fichier excel d’import de rubriques et de création de comptes 
- Fichier excel d’alimentation des dates de consigne 
- Relance auto mail des artistes / classes 
- Tickets  

### Exploitation - Nettoyage du code et harmonisation

### 

- Passage en SPIP 3.2 (php7) 
- Optimisation SPIP  
    - mise en compatibilité avec les dernières versions de SPIP 
    - utiliser les nouvelles nomenclatures de balises plutôt que les variables globales php 

- Harmoniser les mots clefs et les types_objets 
    - type-objet : consigne,reponse, article, article_evt, ressource 
    - cible : mots-clefs : consignes, travail_en_cours, blogs, evenements,ressources 

- Passer en mots-clefs toutes les références à des rubriques statiques : forum et afficher les classes 
- Finaliser les activations automatiques à l’installation du plugin 
**

### BugFix

### 

- Pb de droits admin restreint / crayons : [https://github.com/ccnum/plugin_thematique_laclasse/issues/61](https://github.com/ccnum/plugin_thematique_laclasse/issues/61) 
- Signature forum pas correcte si le prof administre plusieurs classes 
    - http://design.laclasse.com/spip.php?article73&mode=complet 

- Faire en sorte que les logos d’articles apparaissent (exemple : cité du design / espace ressources) 

- Le permalien de la partie discuter avec ne fonctionne pas 
- Désactiver validation des forums en deux temps et simplifier les affichages 

- Vue Médiathèque 

- Pb accès ressources direct : [http://aqueduc.thematiques.localhost/spip.php?page=sommaire&option=classe#filter-classe-45](http://aqueduc.thematiques.localhost/spip.php?page=sommaire&option=classe#filter-classe-45) 
- Ajouter blogs, consignes, espace ressource 
**

### Développement fonctionnel

### 

- Amélioration ergonomie 
    - Navigation 2 colonnes 
    - Actualités dynamiques 

- Amélioration de l’édition 
    - Possibilité de suppression des contenus depuis l’interface publique 
        - articles 
        - forums 

    - Mise en place d’un WYSIWYG 
        - à étudier 

- Gestion des droits avancés 
    - Consolidation du blocage d’accès au blog pédagogique 
    - Administration multiclasse pour un prof sur les forums 

- Mettre en valeur les actualités 
    - Publication des dates du projet au début de l’année 
    - Pastilles animées sur les items du bas pour donner le nombre de publications récentes ou à venir (15 jours) 

- Bloquer l’année pour les projets non actifs (finisterrae) 
- Associer automatiquement la rubrique de publication à la connexion  
    - si prof : rubrique de classe 
    - si intervenant 
        - consigne 
        - espace ressources 



###   