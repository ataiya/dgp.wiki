![http://gfx.uvic.ca/teaching/dgp/hw2.jpg](http://gfx.uvic.ca/teaching/dgp/hw2.jpg)

Mesh simplification is important for making the complexity of large meshes manageable, allowing transmission such as on the internet for instance, and providing control for level of detail operations. We will be implementing modern and widely used mesh simplification methods. More specifically, the goal of this assignment is to write a mesh simplification system based on **halfedge collapse** and quadric error metrics. The textbook [1] contains a *very* concise description of the original algorithm [2].  

## Implementation guidelines
Implementing quadric **half**edge collapse might sound daunting, but the provided data structure will *substantially* simplify this task (debugging topological updates would have been the hardest portion of this assignment). To further simplify your life, remember to start from simple models (e.g. a cube) and progressively move on to more complicate cases.
Remember a quadric is a way to represent point-to-plane distances in a compact matrix form (please refer to the slides for more details). A short summary of the algorithm is:

1. Implement the ```Quadric.h``` class and compute quadric matrices $Q_i$ for all initial vertices $v_i$
2. For each source vertex $v_i$ and its outgoing halfedges $h_{ij}$ **simulate** the operation of collapsing vertex $i$ onto vertex $j$ and compute the resulting approximation error (i.e. evaluate (Q_i+Q_j) at the vertex $v_j$. If the operation is invalid ignore the potential collapse. Invalid collapses are defined as the ones that produce a non-manifold configuration (or a face fold-over).
3. For each source vertex, insert the best collapse operation (i.e. which outgoing halfedge and the associated cost) in the priority queue, *note: carefully read the priority queue code we provided for this task!*
4. Pop from the queue the halfedge representing the collapse operation introducing the least error and execute it. Make sure you update the quadrics in the one-ring neighborhood (and the priority queue elements) as the simulated collapse costs will be changed. Execute this operation in a loop, and break the loop when the target number of vertices is reached.

## Extra requirements for 586A (graduate course)
Graduate students are expected to implement (a portion of) "Variational Shape Approximation" (VSA). A concise description of the algorithm is found in Chapter 7.3.1 of [1], although I expect you to have read the original paper [5] as well. Note you do not have to implement the full algorithm. I only expect you to implement the planar primitive discovery phase (w.r.t. L22 metric). The triangulation approach in [5] is tedious, but you *might* want to impress us and implement a recent extension [6].

## Academic honesty and README.txt
For an example of some of the ideas involved and what you can achieve, you can download code and demos [2,3]; Meshlab also has an implementation of this algorithm you can use for comparisons (search for quadric in the "filter" menu). Clearly, it would be wrong to simply (or otherwise) copy code from those or other sources, though I have no objection to your looking at the source code in them for *inspiration or understanding*. Part of your task is to figure out how best to present your results, your README file will contain a brief description. Failure to fully document the results of your program will make the graders very unhappy. Being honest, **noting what works and what doesn’t work for all the features** will make the assignment much easier to grade (and the grader happier).

## Advanced tasks (optional)
* **Geomorph** Implement the necessary changes to generate a progressive transition from a coarse model with a small number of faces to a detailed dense model. This technique was introduced in [3] and a video of the result can be seen [here](http://gfx.uvic.ca/teaching/dgp/hw2/progmesh.mov). You simply need to write out the list of edge collapses to a file, as you simplify your model down to some small number of faces. Then, you can read in this file, and invert the order (you now need to perform vertex splits to do the opposite of the edge collapse) to create a progressively more detailed mesh. As above, you should include some form of control (simple keyboard control is fine) to make your mesh coarser or more detailed. You should also implement *geomorph*, to create a smooth animation of your LOD transitions. 
* **Quadrics Visualization** Add a rendering class to display the quadrics ellipsoids as it was done in Garland's paper [2].
* **Edge Collapse** Halfedge collapse does not work very well for extreme decimation, as the location of the merged vertex is simply the one of the halfedge target. Implement the full **edge collapse** procedure discussed in [2], by solving for the optimal position of the collapsed vertex. You can also compute the **kernel of a polygon** to identify a region for optimal positioning of the collapsed vertex that will not cause fold-over configurations.

## Acknowledgements
This assignment has been adapted from a number of sources, including material from Ravi Ramamoorthi (UC Berkeley), Mario Botsch (Bielefeld), Szymon Rusinkiewicz (Princeton), Igor Guskov (Caltech) and Mark Pauly (EPFL).

## References
1. Chapter 7 of Botsch et al. "Polygonal Mesh Processing", AK Peters 2010 
2. Michael Garland and Paul S. Heckbert. "Surface Simplification Using Quadric Error Metrics", SIGGRAPH 1997 [(PDF)](http://www.cs.cmu.edu/~./garland/quadrics/quadrics.html)
3. Hughes Hoppe "Progressive Meshes", SIGGRAPH 1996 [(PDF)](http://research.microsoft.com/en-us/um/people/hoppe/proj/pm)
4. David Luebke, Benjamin Watson, Cohen Jonathan, Martin Reddy and Amitabh Varshney. "Level of Detail for 3D Graphics", Elsevier Science 2002 [(LINK)](http://dl.acm.org/citation.cfm?id=863276)
5. David Cohen-Steiner, Pierre Alliez, Mathieu Desbrun, "Variational Shape Approximation", TOG'04 [(PDF)](lvelho.impa.br/ss04/lectures/var_sha_app.pdf)
6. David Salinas, Florent Lafarge, Pierre Alliez. "Structure-Aware Mesh Decimation", Computer Graphics Forum, 2015 [(PDF)](https://hal.inria.fr/hal-01111203)
