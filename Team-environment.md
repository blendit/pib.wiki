## Overview

The proposed approach to build large realistic environment is based on a refinement method. The main steps of the generation are:
  1. The elevation map (plain, hills, mountains, lakes, sea, ...)
  2. The features (rivers, woods, cities, ...)
where details may vary, depending on the feature. However, there often are clear dependencies between the steps.

More precisely, [STdB11] describes an architecture based on solving conflicts and interactions between features and seems to be a good start. It will of course need to be adapted to the actual implementation of all the layers.


## Wider terrains

To manage all the features that interact with the elevation map (rivers, roads, ...), [GGP+15] describes a tree-based structure:
  * the features are stored at the leaves
  * and the nodes decribe how the features are combined into the final map

Generating some features may require specific algorithms, e.g. [GMPG10] for roads between cities or L-systems for vegetation.


## Cities

For cities, the generation pipeline is even more detailed:
  1. Generate the main avenues and the smaller streets
  2. Divide each block (delimited by streets) into parcels
  3. Populate each parcel with an appropriate building

For the first step, [CEW+08] describe a method that relies on tensor maps. For the second step, the method of [VKW+12] seems to give good results.


After having generated city elements, they can be merged together according to a method described in [LSWW11]. However, generation should be tackled first.


# References

## Guillaume

I've focused on high-scale features and on methods allowing *a posteriori* editing.

[CEW+08](http://www.peterwonka.net/Publications/pdfs/2008.SG.Chen.InteractiveProceduralStreetModeling.pdf)
Chen G., Esch G., Wonka P., Müller P., Zhang E.:
Interactive procedural street modeling.
*ACM Transactions on Graphics (SIGGRAPH) 27*, 3 (2008), 103:1–103:10.

[GGP+15](http://liris.cnrs.fr/~egalin/Pdf/2015-terrain-from-primitives.pdf)
Génevaux J.-D., Galin E., Peytavie A., Guérin E., Briquet C., Grosbellet F., Benes B.:
Terrain Modelling from Feature Primitive

[GPMG10](http://arches.liris.cnrs.fr/publications/articles/EG2010_ProceduralGenerationOfRoads.pdf)
Galin E., Peytavie A., Maréchal N., Guérin E.:
Procedural generation of roads.
*Comput. Graph. Forum 29*, 2 (2010), 429–438.

[LSWW11](https://www.cg.tuwien.ac.at/research/publications/2011/lipp2011a/lipp2011a-draft.pdf)
Lipp M., Scherzer D., Wonka P., Wimmer M.:
Interactive modeling of city layouts using layers of procedural content.
*Comput. Graph. Forum 30*, 2 (2011), 345–354.

[STdB11](https://graphics.tudelft.nl/Publications-new/2011/STDB11a/STDB11a.pdf)
Smelik R. M., Tutenel T., De Kraker K. J., Bidarra R.:
A declarative approach to procedural modeling of virtual worlds.
*Computers & Graphics 35*, 2 (April 2011), 352–363.

[VKW+12](https://www.cs.purdue.edu/cgvlab/papers/aliaga/eg2012.pdf)
Vanegas C. A., Kelly T., Weber B., Halatsch J., Aliaga D., Müller P.:
Procedural generation of parcels in urban modeling.
In *Computer Graphics Forum: Proceedings of Eurographics 2012* (2012), Eurographics Association.

The following paper collects many references:
[STBB14](https://graphics.tudelft.nl/Publications-new/2014/STBB14/bidarra.CGF.2014.pdf)
Smelik R. M., Tutenel T., Bidarra R., Beneš B.:
A Survey on Procedural Modelling for Virtual Worlds.
*Computer Graphics Forum 33*, 6 (2014), 31–50.

##Octave
[MPB05](http://jmarvie.free.fr/Publis/2005_TVC/tvc2005.pdf)
Marvie J.-E., Perret J., Bouatouch K. :
The FL-system: a functional L-system for procedural geometric modeling.
*The Visual Computer*
June 2005, Volume 21, Issue 5, pp 329-339 


[BPPS99](http://algorithmicbotany.org/papers/arrange.i3d1999.pdf)
Bernheim Brush AJ, Power JL, Prusinkiewicz P, Salesin DH :
Interactive Arrangement of Botanical L-System Models
*Proceedings of the symposium on interactive 3D graphics*
1999, pp 175–182