# Réunion #0 - 6/10
Prendre des notes : bien.

### Répartition du travail
* **code:** Etienne, Pijus, Raphaël
* **Génération et animation de foules:** Dimitri, Hubert, Johanna
* **Génération de Terrain:** Guillaume
* **Génération de ville, architecture:** Benjamin, Octave

# Réunion #1 - 8/10

### Consignes d'utilisation de git (cf [[Repository organisation|Repository-organisation]])
* Les ajouts doivent être labelisés
* Toujours faire un pull avant de modifier les fichier du git
* Ne jamais modifier la branche master car tous ce qui est dessus doit être stable
* Ne pas utiliser la commande merge mais faire un pull request en graphique 
* Création de nouvelle branche dans deux cas: nouvelle fonctionnalité et débug
* Faire attention à bien être sur la branche depuis laquelle on veut créer la branche
* Nommage des branches: feature-num_issue ou feature-num_issue

# Réunion #2 - 15/10

### Distribution des work packages.
* **WPQ:** communication (projet open source): _Raphaël_, Etienne, Johanna.
* **WP1:** Blender core qui s'occupe du code blender: _Etienne_, Pijus, Raphaël.
* **WP2:** bibliographie foule: _Johanna_, Dimitri, Victor.
* **WP3:** bibliographie environnement: _Guillaume_, Benjamin, Octave.
* **WP4:** foule: _Johanna_, Dimitri, Victor, Etienne, Pijus.
* **WP5:** environnement: _Guillaume_, Benjamin, Octave, Etienne, Raphaël.
* **WP6:** GUI: _Victor_, Etienne, Guillaume.
* **WP7:** demonstrateur (peut-être des utilisateurs de la communauté): _Etienne_, Dimitri, Johanna.

### Travail fait et à faire
* **WPQ:** Contact d'Etienne qui connait bien 3Dmax; contacter Emile Cohl (école d'art de Lyon) pour avoir des testeur exterieurs.
* **WP1:** lecture de la doc python pour blender, GPL imposé.
* **WP2:** MakeHuman -> logiciel qui permet de generer des foules et de les importer dans blender; surtout des article pour les mouvements même des foules et pas pour la génération. Deadline pour les lectures des papier (retour sur les decisions prises): fin des vacances.
* **WP3:** articles sur les générations de villes et de terrain; on part sur des terrains plutôt réalistes. Deadline premier point biblio: fin des vacances.
* **WP6:** quel type d'interface: client lourd ou client web?

# Réunion #3 - 22/10
* Travail sur la foule : deux types de mouvements (automates cellulaires, trajectoire avec un minimum d'énergie). 
  + (Victor) Automates cellulaires : un individu à une trajectoire, et ensuite il essaie de coller par rapport aux cases qui peuvent être vides/murs/personne. Des fois paramètres d'exclusion. Trajectoire précalculée selon champ de vecteurs -> beaucoup de précalcul ? Pas retenu
  + (Dimitri) Idée, chaque personne à un but, et veut y arriver en dépensant un minimum d'énergie. Approche : précalcul petit sur un dt, puis ensuite grosse approximation sur le reste du chemin pour avoir quand même une idée de ce qu'il se passe. Gestion de la collision aussi. Complexité linéaire ? A voir, pas forcément le premier problème. Implémentation du graphe ?
  + Questions : pour le moment, deux types de foules à modéliser facilement (foule normale, issues de secours). Mais émeute plus difficile. Foule immobiles dans un stade, non ?
  + Objectif : pseudocode, caler des animations (personne par rapport à sa trajectoire, etc)

* Travail sur l'environnement : 
  + (Guillaume) Paysage en entier (par échelle décroissante). Base : paysage, puis résolution/interaction. Génération de relief aussi. Ville : route, rue, morceaux pour les bâtiments. Problème : pas grand chose pour la petite échelle, mais on peut prendre des modèles
  + (Octave) Réseau routier à base de champs de tenseurs ?
  + Comment faire le rendu ? Problème des détails à grande distance trop coûteux ?
  + Objectif : préciser les papiers

* Codage
  + Objectif : slides, pour comment tout implémenter dans Blender. Orienté Objet ?
  + Objectif : Regarder les courbes dans blender


A la rentrée : on se retrouve pour 2h, et après on commence à coder.


# Réunion #4 - 05/11

Compte-rendu : 

* Communication (à faire absolument dans deux semaines)
  + expliquer les WP etc sur le site.
  + contacts externes, pas trop de nouvelles pour le moment
  + images de foules à ajouter sur le site

* Blender Core : tout à l'air bien fait dans Blender pour coder Python, une console de débug permet de transformer une action souris et un code python. Préparation d'une présentation sur comment coder pour Blender.

* Biblio foule : article choisi pour les mouvements, pseudocode en cours. 
  + Animation d'un squelette qui marche avec une vitesse variable à la main dans Blender (VL)
  + Expliquer pourquoi on a rejeté certains articles
  + Pas de MakeHuman pour le moment, on laisse l'user fournir ses modèles
  
* Biblio environnemnet
  + Plein de papiers sélectionnés car assez spécialisés. Génération incrémentale par niveaux. Pas encore de pseudocode. Possibilité de "mélanger" les papiers ?
    * Architecture globale d'un environnement
    * Terrain complet
    * Ville

* Codage foule et env : en attente des biblio respectives

* GUI : idem

* Démonstrateur

**Choix biblio foule** : choix d'un article pour bouger des foules sur des principes du moindre effort (résultats ont l'air bien). Quelle surface on met ? Il faut faire un maillage dans endroits disponibles, puis on peut faire des zones interdites. 
Algo : pour chaque bonhomme, trouver les vecteurs vitesse possibles pour éviter les gens et les obstacles (pour cela, il considère les vecteurs vitesse possible des autres). Puis on tente de minimiser une fonction un peu plus globale. Pour éviter les collisions : intersection d'hyperplans. Gestion de l'objectif (destination finale) : pas trop abordé dans l'article, ça dépend des types de foules (plusieurs lieux avec des probabilités ? comme ça on peut définir des espèce de points d'intérêts en augmentant plus ou moins les probas). 
  * Passage à l'échelle de ce type d'algorithme ? Surtout quand on est loin par exemple ?
  * On pense plutôt faire chaque personnage qui a son propre objectif. Chemin sous forme d'ensemble de points. Transformation de cet ensemble de points en une courbe ? 
  * Environnement : zone sur laquelle on peut aller. Graphe approximation qui permet de savoir vers où aller. 
  * Difficultés : par exemple pentes, escaliers. (vitesse à définir dans chaque zone). On peut tenter des projections en 2D ? Symétrie des pentes ? Gestion de plusieurs niveaux ? L'algo gère les obstacles mais est assez peu détaillé. Problème d'approximation d'espace en un graphe à réfléchir ?
  * Possible de coder dès la semaine prochaine normalement
 
**Choix biblio env** : 
  * structures de données dans les papiers
  * principe (STdB11) : 
    + on commence par fixer (user) le fond du terrain, on ajoute montagnes/rivières/... Structure : arbre, dont les feuilles sont les objets, et les noeuds comment on modifie (la rivière creuse le terrain, la montagne s'efface progressivement avec des collines...). 
    + Puis par exemple on rajoute une ville, et on gère l'interaction ville/rivière, ville/route, ... Interaction objet/objet, et l'user peut ajouter des interactions. Code générique, où on pré-rentre ensuite des interactions
    + Niveaux : altitude, puis type de terrain, puis eau, réseau routier, etc
    + Problème : surfaces implicites, comment on génère une route, un réseau routier, (routes dans un second temps)... 
    + Génération de route : algo beaucoup plus fin à base de champ de vecteurs
    + Interaction avec le générateur de foule ? Problème. Aplatir la ville ?
    + But : refaire l'interface à plusieurs niveaux
    + Source de modèles à récupérer ?

**Présentation de Python ensuite**


# Réunion #5 - 12/11

* Comm' : éventuellement donner des motivations. Mettre sur les forums l'url du site
* Blender Core : fin de vie, présentation tout à l'heure
* Biblio Foule : Pas encore de pseudocode. Notion de performance ? Décomposition faite : 
  + Graphe et quadrillage
  + Minimum sur le graphe avec Dijkstra
  + Champ de vitesse
  + Zones et minimisation
  + Animation de la marche ?
* Biblio Environnement : étapes déjà découpées par les articles. Pas mal de dépendances pour la création du code (sauf villes ?)
* Communication Foule/Env pour que les structures de données soient cohérentes
* WP4/WP5/WP6/WP7 : rien pour le moment
* WP8 : Ok aujourd'hui :D

# Réunion #6 - 26/11

Appel avec Eddy Caron:
* Pour blender core, il faudrait laisser une trace écrite dans le rapport mi semestre
* Biblio foule : il manque encore des choses concernant l'animation des personnages
* Biblio environnement : finit (plutôt)
* Pour le WP foule : diagramme des classes du code. Dimitri a commencé à coder le graphe. Architecture du code en discussion mais bien avancée. Approximation de l'espace par un graphe. On récupérera une classe environnement du groupe environnement, on ajoute un graphe sur celle-ci, puis classes individu et foule, qui sait gérer une liste d'individus et l'environnement pour gérer la foule.
* Pour le WP environnement : tout début d'architecture. Une classe de base pour toutes les couches, puis une classe par couche. Générer la structure d'arbre pour les rendus pour la carte des hauteurs.
* WP GUI : ràs. Il faudrait mettre du monde dessus ? Problème, Victor a peut être trop de travail à l'heure actuel sur le WP foule, on va attendre un peu. Rajouter qq'un dans le groupe GUI
* WP Demo : Il faudrait réfléchir à un proto minimaliste.

Objectifs à fixer ? Après la finalisation de l'architecture du code


TODO IMPORTANT pour réunion #7 : il faut quoi, quand, comment pour le rapport de mi-je ne sais pas quoi ?

# Réunion #8 - 3/12

* rapport : repartir de la proposal. Ajouter tout ce qui a été fait, et ce qui reste faire. Envoyé à un expert extérieur (ie espèce d'audit à mi-parcours). A mi-parcours, tout ce qui est et reste à faire doit être plus clair que la proposal. Ne pas dire qu'on a tout fait, mais qu'il reste des trucs à faire (et qu'ils seront faisable). L'évaluation finale prend en compte ce rapport de mi parcours, des notes de l'expert, des objectifs tenus, ... Pas plus de 20 pages. _**DEADLINE le 17/12.**_
* blender core : terminé.
* foule : classes sont codées. On sait pas faire les surfaces (sols et interdites). Besoin dans la classe environnement. Champs de vecteurs à faire (numpy ?). Côté animation des personnages : add-ons cassés par les MAJ, puis animation depuis le début. A définir : path, puis regarder rigify, et os ensuite ? Définition des structures. Liste de points vs couple centre et marge de déplacement ? A faire. Compliqué d'utiliser blender pour animer des personnages, déjà sur des surfaces planes.
* environnement : pas grand chose de fait. 
* gui/démo : rien du tout.

# Réunion #9 - 7/1
* WP0 : rapport à ajouter sur le site ?
* WP1 : ok, quelques tests unitaires rajoutés
* WP2 : Victor et Pijus travaillent sur l'animation de personnages encore
* WP3 : Fini ?
* WP4 : Réfléchi à quoi faire, comment. Ajout de tests unitaires
* WP5 : On a commencé à coder dans ~ toutes les directions. Echéance ? D'ici 3 semaines pour les features. Même si on peut les ajouter ensuite. Pas encore d'interface avec Blender.
* WP6 : Rien
* WP7 : Rien. Décider ce qu'on veut montrer durant le démonstrateur. Draft au niveau du démonstrateur à faire ?



# Réunion #10 - 17/2
* Crowd : avancement sur le calcul des champs de vitesse. La partie code pur est finie, reste à tester (tests unitaires + matplotlib) et améliorer. Nombre de branches en cours ? Une à merger bientôt. Interface pour blender ? Pas du tout envisagée pour le moment. Il reste à faire la partie qui permet de tout relier, ainsi que la construction du graphe et l'update. Pas d'interactions graphe / génération des vecteurs.
* Crowd, modélisation : script qui prend une liste de points, qui crée le schéma dans blender, calculs pour juste générer les mouvements sur le schéma. Refusion avec l'autre bout de crowd ? Abandon de l'animation pour le moment, prend trop de temps, plus pour les artistes. Pb: marche va pas s'adapter à la vitesse du personnage, etc.
* Env : à faire : interface avec Blender, avoir des vraies features qui représentent des trucs.
* Notes : ca va pas du tout mais c'est pas de votre faute. Projet sur une année, bof ? "vraie souffrance", première année où je ne vis pas le projet. Pas de communication sur la mailing list. Découpage pas évident avec les branches. Même type de problèmes dans les autres groupes. Changement d'échelle : plus proche des ERC. Applications des mêmes choses : fiches de service : pour chaque semaine, indiquer combien d'heures vous avez passé sur tel ou tel WP. Etre capable de savoir qui a bossé sur quelle ou quelle partie. Document partagé. Case désignation : ce qu'on a fait. Déclaration des heures et validation par le chef de projet. Pour le premier semestre, on a décidé de très peu noter la partie code. Critères de notation : rapport final (note commune à tout le monde), participation aux groupes de travail, partie travail hors WP (contribution code, bonus sur la proposal, bonus leader des WPs, formations/présentations, bonus communication) (bonus de 0 à 1.81), et note de soutenance aussi (comparaison des groupes). (soutenance : comment tout s'est construit (expliquer les difficultés) + démo)
* Réorganisation des WPs : commencer les diverses interfaces de Blender. Pour le WP GUI : changer Raphaël et Guillaume. WP Env : Octave plus là. 

## Work packages

* **WP0: communication** (projet open source): Raphaël, Etienne, Johanna.
* **WP4: foule:** Johanna, Dimitri, Victor, Pijus, Etienne.
* **WP5: environnement:** Guillaume, Etienne, Raphaël, Benjamin.
* **WP6: GUI:** Victor, Etienne, Raphael.
* **WP7: demonstration:** (peut-être des utilisateurs de la communauté): Etienne, Dimitri, Johanna.

# Réunion #11 - 11/03
Remise au point fiche de temps de travail
* Nouvelles de l'évaluateur : plus tard.
* **WP0** faire une MàJ du site web (related work par exemple [pour WP3, il y a le wiki])
* **WP2** fini
* **WP4** Victor : surtout la GUI, animation de foule un peu de côté ; Dimitri&Johanna : encore du code : minimisation d'énergie, il faut merger des branches, et définir l'environnement. Recoder les parties du graphe car trop complexe pour être utilisé de manière effective ? Etienne : on changera après mais ce qu'il faut est un truc fonctionnel. Prototype fonctionnel : voir à quel point il faut bidouiller avec blender. Pijus : il faut encore jouer avec le temps, petite animation qui marche (démo avec des vitesse constantes \o/)
* **WP5** Ajout d'issues avec différentes priorités (d'abord CLI/GUI, puis textures, etc). Guillaume pour les villes : peut être remettre des routes dans les villes pour des soucis d'efficacité ou non ? Article un peu compliqué, recherche de bibliothèque externe (scipy).
* **WP6** Victor : encore de la prise main, arrive bientôt à faire des paths aléatoires. Veut des demandes d'interfaces (boutons, champs, etc) (ergonomie ?). Ca serait bien que chaque groupe dessine son interface graphique. (Points de départ/arrivée ; polygones d'exclusion)
* **WP7** démo : pas vraiment pensé encore, quelques démos d'interface

# Réunion #12 01/04
* **WP0** toujours faire MàJ du site web (d'ici à la semaine prochaine) + un paragraphe de résumé du projet (d'ici le **6/4**)
* **WP4** foule débuguage du code ; Pijus : petit problème d'approximation : quelle précision doit-on donner ? attente des données du code.
* **WP5** interface : en cours... grease pencil ; interface végétation : bientôt implémentation des modèles (Etienne) ; (Guillaume) essayer les villes, problèmes avec scipy pour intégrer les lignes de champs ; pas d'implémentation de textures pour le moment (au pire, on peut les faire à la main). plus important de faire les modèles. Routes droites + virages ok.
* **WP6** redondance avec WP5 ; Victor : GUI pour foule, on avance tranquillement. Problème de plusieurs panneaux et formulaires
* **WP7** pas commencé, à faire vite, Johanna doit commencer la semaine prochaine