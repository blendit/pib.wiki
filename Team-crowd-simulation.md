## Overview

To different types of crowd will be generated
 * Moving crowds using a strategy of minimization of the energy of the walker. 
 * Motionless crowds
 
## Moving crowds

For moving crowds, the idea is to use the least effort approach given in this page: http://gamma.cs.unc.edu/PLE/pubs/PLE.pdf.

* Environment: /!\ graph generation.
* Objective generation: Some interest points and probability for the crowd to go to them (baking: clic -> assign objectives). Possibility to modify the objectives after the baking.

### Taches
* 0) classe de l'individu
* 1) cadrillage/mise en place du graphe
* 2) approximation (sur le graphe)
* 3) calcul du champ de vitesse autorisée
* 4) minimisation (champ de vitesse+graphe)
* 5) update du graphe (influence de congestion)
* 6) animation de marche

### Méthode
* définir inputs et outputs, classe dont c'est la méthode
* coder en PEP8


### input/output/classe
* classe individu: skeleton rigify, position, variable type d'animation, vitesse caracteristique, vitesse max, ensemble des positions (a parametrer), animations predefinies
* classe foule: ensemble d'individus
* classe environnement: demander aux environementeux
* classe environnement_bis: herite de environnement, avec le graphe en plus
* cadrillage: méthode d'un graphe (création) input?, output NIL
* approximation sur le graphe: méthode du graphe, input: position individu (a t+dt) ,objectif; output: poids (distance) de type double int
NB: postition de l'individu\rightarrow on cree le noeud 0 \rightarrow creation des listes d'adjacence et algo dijsktra
* calcul du champ de vitesse autorisee: methode de l'objet *foule*, input: l'indice de l'individu, nvironement, output: tableau de vecteurs vitesse
* minimisation: methode de individu, input: poids/distance (de l'approx), champ de vitesses, output: NIL (met a jour l'indiv)
* update du graphe: methode du graphe, input: foule, output NIL
* animation de marche: methode de l'individu, input: environnement, output: depend de BLENDER CORE

# References

* [GCCDLM](http://gamma.cs.unc.edu/PLE/pubs/PLE.pdf) Guy S. J., Chhugani J., Curtis S., Dubey P., Lin M., Manocha D., PLEdestrians: a least-effort approach to crowd simulation, _Proceedings of the 2010 ACM SIGGRAPH/Eurographics Symposium on Computer Animation_, (2010).
* [VGLM](http://gamma.cs.unc.edu/ORCA/publications/ORCA.pdf) Van den Berg J., Guy S. J., Lin M. C., and Manocha D.: Reciprocal n-body collision avoidance, _Proc. Intl. Symposium on Robotics Research_, (2009). 
* [ANIMATION](https://hal.inria.fr/inria-00527534)Franck Multon  Laure France  Marie-Paule Cani  Gilles Debunne: Computer Animation of Human Walking: a Survey
 