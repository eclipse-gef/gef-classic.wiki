# Zest

Zest: The Eclipse Visualization Toolkit, is a set of visualization components built for Eclipse. The entire Zest library has been developed in SWT / Draw2D and integrates seamlessly within Eclipse because of its recognized design.

![zest_screenshot](https://github.com/eclipse/gef-classic/assets/70652978/ccd7963c-b525-4f94-81ba-acf6c1a7264d)

# Overview

Zest has been modeled after JFace, and all the Zest views conform to the same standards and conventions as existing Eclipse views. This means that the providers, actions and listeners used within existing applications can be leveraged within Zest.

The Zest project also contains a graph layout package which can be used independently. The graph layout package can be used within existing Java applications (SWT or AWT) to provide layout locations for a set of entities and relationships.

# Features

Zest is a visualization toolkit with a growing number of viewers (Static Graph Viewer), all of which aim to be easy to program against. We are actively looking for new visualizations to include in the toolkit.

![zest_screen1](https://github.com/eclipse/gef-classic/assets/70652978/be2e7938-c77b-498c-aeef-aea63a942f30)

The Zest graph layout package provides the following layout algorithms:

- Spring Layout Algorithm
- Tree Layout Algorithm
- Radial Layout Algorithm
- Grid Layout Algorithm