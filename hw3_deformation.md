![hw3_deformation_preview.png](hw3_deformation_preview.png)

Mesh deformation is a fun way to edit meshes, allowing you to build modeling interfaces that enable complex transformations on meshes by manipulating only a few control points. For this assignment, you will be implementing three different (but similar) deformation methods:

1. By solving a linearized formula for stretching and bending energies. ("Linearized deformation")
2. By deforming a low-frequency version of the mesh and applying displacements on top of it. ("Multi scale deformation")
3. By using the non-linear "As-Rigid-As-Possible Surface Modeling" technique, which iteratively optimizes for rigid rotations and positions.

The three different deformation techniques above are ordered in increasing complexity, so it's recommended to take them on one-by-one in the order above.

You can see a video of ARAP in action on [YouTube](https://www.youtube.com/watch?v=nHjmkas3bzA).

## Academic honesty and README.txt
For an example of some of the ideas involved and what you can achieve, you can download code and demos [2,3]; Meshlab also has an implementation of this algorithm you can use for comparisons (search for quadric in the "filter" menu). Clearly, it would be wrong to simply (or otherwise) copy code from those or other sources, though I have no objection to your looking at the source code in them for *inspiration or understanding*. Part of your task is to figure out how best to present your results, your README file will contain a brief description. Failure to fully document the results of your program will make the graders very unhappy. Being honest, **noting what works and what doesn’t work for all the features** will make the assignment much easier to grade (and the grader happier).

## Advanced tasks (optional)
* Extend the UI to a 3D mesh.
* Add a rotation widget (see ARAP video).
* Allow programmatically selecting handle and constraint vertices (see ARAP video).

## Acknowledgements
This assignment has been adapted from a number of sources, including material from Ravi Ramamoorthi (UC Berkeley), Mario Botsch (Bielefeld), Szymon Rusinkiewicz (Princeton), Igor Guskov (Caltech) and Mark Pauly (EPFL).

## References
1. Chapter 9 of Botsch et al. "Polygonal Mesh Processing", AK Peters 2010 
2. Mario Botsch, Olga Sorkine. "On Linear Variational Surface Deformation Methods", TOG'08 [(LINK)](http://dl.acm.org/citation.cfm?id=1320845)
3. Olga Sorkine, Marc Alexa. "As-Rigid-As-Possible Surface Modeling", Eurographics Symposium on Geometry Processing '07 [(PDF)](http://www.igl.ethz.ch/projects/ARAP/arap_web.pdf)
4. "CGAL 4.9 - Triangulated Surface Mesh Deformation", [(LINK)](http://doc.cgal.org/latest/Surface_mesh_deformation/)

