Zest: The Eclipse Visualization Toolkit, is a set of visualization components built for Eclipse. The entire Zest library has been developed in SWT / Draw2D and integrates seamlessly within Eclipse because of its recognized design.

![zest_screenshot](https://github.com/eclipse-gef/gef-classic/assets/70652978/ccd7963c-b525-4f94-81ba-acf6c1a7264d)

# Overview

Zest has been modeled after JFace, and all the Zest views conform to the same standards and conventions as existing Eclipse views. This means that the providers, actions and listeners used within existing applications can be leveraged within Zest.

The Zest project also contains a graph layout package which can be used independently. The graph layout package can be used within existing Java applications (SWT or AWT) to provide layout locations for a set of entities and relationships.

# Features

Zest is a visualization toolkit with a growing number of viewers (Static Graph Viewer), all of which aim to be easy to program against. We are actively looking for new visualizations to include in the toolkit.

![zest_screen1](https://github.com/eclipse-gef/gef-classic/assets/70652978/be2e7938-c77b-498c-aeef-aea63a942f30)

The Zest graph layout package provides the following layout algorithms:

- Spring Layout Algorithm
- Tree Layout Algorithm
- Radial Layout Algorithm
- Grid Layout Algorithm

# Zest 2.x

## New subgraph rendering

In Zest 2, subgraphs can hide their contained nodes or add different
types of additional information about *pruned* elements:

### LabelSubgraph

Each subgraph is represented as a separate graph item: a label showing
the number of nodes contained within it. It can be subclassed to show
other kinds of information.

![150px](https://github.com/user-attachments/assets/728a0546-be78-4aec-a367-8101ae9a0e54)

### TriangleSubgraph

Each subgraph is represented as a triangle. It's designed specifically
to work with *SpaceTreeLayoutAlgorithm* (see below) and assumes that
nodes *pruned* inside it form a tree structure. Properties of this
structure are visualized by properties of the triangle. The height of
the triangle corresponds to the height of the tree, the length of the
triangle's base corresponds to the total number of leaves in the tree
and the luminance of the triangle's color corresponds to the average
number of children for each node in the tree (which can be understood as
the density).

![Zest-tree-subgraph-triangle.png](https://github.com/user-attachments/assets/c7f2ce52-ec70-4f73-8a26-dd25ecf8e43a "Zest-tree-subgraph-triangle.png")

### PrunedSuccessorsSubgraph

Each subgraph is represented as a little label showing how many direct
successors are *pruned*.

![Zest-tree-subgraph-successors.png](https://github.com/user-attachments/assets/7640d0cf-9441-473a-a609-b4106bf3914d "Zest-tree-subgraph-successors.png")

## New layout algorithms

### SpaceTreeLayoutAlgorithm

*SpaceTreeLayoutAlgorithm* keeps track of node positions all the time,
always trying to form a nice tree structure. This means movement of
nodes with the mouse is somehow restricted (you can move a node within
its current layer, but only if it doesn't cause nodes to be pushed out
of the graph area. When an *expand* operation is requested on a node,
the node is centered and its subtree is shown, as long as there's enough
space (other parts of the tree can be collapsed to extend available
space).

![Zest-tree-layout-spacetree.png](https://github.com/user-attachments/assets/a5343273-a18a-44b8-8286-58e96b081f1a "Zest-tree-layout-spacetree.png")

### DirectedGraphLayoutAlgorithm

*DirectedGraphLayoutAlgorithm* was designed with the [PDE Dependency
Visualization](http://www.eclipse.org/pde/incubator/dependency-visualization/index.php)
in mind and is based on its layout algorithm. Initially only nodes
without predecessors are *expanded*. Other nodes become visible if they
have at least one direct predecessor which is visible and *expanded*.
*Collapsed* nodes can have outcoming connections if the target node is
visible because of a predecessor. There's an option to hide such
connections.

![Zest-tree-layout-dag.pmg](https://github.com/user-attachments/assets/c2fa5d3e-91fd-4976-9f7e-fd902225678a "Zest-tree-layout-dag.png")

## Migration from Zest 1.x to Zest 2.x

In Zest 2, the layout API has been reworked. Most code should keep
working just fine. See the Javadoc of the deprecated API for
documentation on migrating to the new API. In a few cases however, code
changes are required.

### Layout Filters

Instead of *org.eclipse.zest.layouts.Filter* use
*org.eclipse.zest.core.widgets.LayoutFilter* (see example below and full
code in
[GraphSnippet8.java](https://github.com/eclipse-gef/gef-classic/tree/master/org.eclipse.zest.examples/src/org/eclipse/zest/examples/swt/GraphSnippet8.java)
in the examples bundle).

```java
LayoutFilter filter = new LayoutFilter() {
  public boolean isObjectFiltered(GraphItem item) {
    if (item instanceof GraphConnection) {
      GraphConnection connection = (GraphConnection) item;
      Object data = connection.getData();
      if (data != null && data instanceof Boolean) {
        return ((Boolean) data).booleanValue();
      }
      return true;
    }
    return false;
  }
};
```

### Custom Layouts

The *AbstractLayoutAlgorithm* class which was previously used to implement Zest 1.x layout algorithms is now used to implement Zest 2.x layout algorithms.  (see example below and full code in
[CustomLayout.java](https://github.com/eclipse-gef/gef-classic/tree/master/org.eclipse.zest.examples/src/org/eclipse/zest/examples/swt/CustomLayout.java)
in the examples bundle).

```java
LayoutAlgorithm layoutAlgorithm = new AbstractLayoutAlgorithm() {
  public void applyLayout(boolean clean) {
    EntityLayout[] entitiesToLayout = context.getEntities();
    int totalSteps = entitiesToLayout.length;
    double distance = context.getBounds().width / totalSteps;
    int xLocation = 0;
    for (int currentStep = 0; currentStep < entitiesToLayout.length; currentStep++) {
      EntityLayout layoutEntity = entitiesToLayout[currentStep];
      layoutEntity.setLocation(xLocation, layoutEntity.getLocation().y);
      xLocation += distance;
    }
  }
};
```

The layout algorithm no longer receives the current nodes and connections as arguments and instead has to get them from the layout context. This variable is automatically set for the `AbstractLayoutAlgorithm` and can be accessed via the protected `context` field.

Instead of the `LayoutEntity` and `LayoutRelationship`, one now has to use the [EntityLayout](https://github.com/eclipse-gef/gef-classic/blob/master/org.eclipse.zest.layouts/src/org/eclipse/zest/layouts/interfaces/EntityLayout.java) and [ConnectionLayout](https://github.com/eclipse-gef/gef-classic/blob/master/org.eclipse.zest.layouts/src/org/eclipse/zest/layouts/interfaces/ConnectionLayout.java), respectively.

By default, the layout algorithm will be called for (almost) every event. The user can decide whether the layout needs to be re-calculated by checking the `clean` flag or alternatively disable it via `setDynamicLayout()` in the Zest [Graph](https://github.com/eclipse-gef/gef-classic/blob/master/org.eclipse.zest.core/src/org/eclipse/zest/core/widgets/Graph.java).

### Compatibility Mode

In order to ease the transition from Zest 1.x based layout algorithms to Zest 2.x, Zest comes with a "legacy" mode that also supports the use of previously implemented algorithms. To use them, the layout algorithms need to be adapted to extend *AbstractLayoutAlgorithm.Zest1* instead of *AbstractLayoutAlgorithm*. Similar subclasses exist for common algorithms (GridLayoutAlgorithm, SpringLayoutAlgorithm, etc...). Note that this mode will be removed in a future release.

### Connection Style Providers

The *IConnectionStyleProvider* and *IEntityConnectionStyleProvider*
interfaces now contain *getRouter* methods returning an
*org.eclipse.draw2d.ConnectionRouter*. Return *null* for the default
router. See
[ManhattanLayoutJFaceSnippet.java](https://github.com/eclipse-gef/gef-classic/tree/master/org.eclipse.zest.examples/src/org/eclipse/zest/examples/jface/ManhattanLayoutJFaceSnippet.java)
in the examples bundle.