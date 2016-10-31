![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.png)

The following code snippets will have hard links to the elements of an Ecore model. The figure above presents a diagrammatic view of the selected Ecore model for which we are going to define a diagram. 

----

### diagram
Immediately after the **metamodel** header, we have to define the **diagram** element . This is a single element that has to be defined in every Xdiagram specification. In our example, _Package_ is the root class, implying that an instance of the diagram represents an instance of it. 

A diagram holds objects, whose type have to be compatible with one of the _containment references_ of the root class. This is defined through **contains** declarations. In our example, _Package_ has only one containment reference (_entities_) to hold _Entity_ objects, which we'll use here.  
```
diagram Package {
   contains entities;
}
```
We can have multiple **contains** declarations, as long as they have different types, which cannot be compatible (there must not exist type-subtype relations. Type compatibility is disallowed, because otherwise there would ambiguity when adding a new node in the diagram regarding to which reference it should be added to.

### node
For each class whose objects we want to represent as nodes in the diagram, we have to include a **node** declaration. Such a declaration has to associate a figure with the node, implying that those objects will be depicted using that figure. The following example is the definition of the _Entity_ nodes of our example as rectangles.
```
node Entity rectangle {
	size 200 100 resizable;
	corner 20;
	background white;
}
```
The first items enclosed in the **node** declaration are the visual properties of the figure, such as **size** (in pixels: _width_ _height_), **background** color, etc. Not all figures have the same properties, for instance, only the **rectangle** figure has the **corner** property for defining round corners (as shown in the example). One may use **invisible** figures, which are particularly useful to form a composition of regular figures.

### child
Nodes may contain **child** figures, which are defined after the enumeration of visual properties. These child figures will be contained in the parent figure of the node. The enclosed declarations of child elements are given in the same manner as in **node**. The attributes of the class that the node is representing may be referred in the properties of both the top-level and child figures. The following example demonstrates a child figure of the _Entity_ node, namely a **label** for the entity name. The label **text** display the value of the attribute _name_ of _Entity_.
```
node Entity rectangle {
	...	
	child label {
		position 0] 15;
		text name;
		size 0] 15;
		font 16;
	}
}
```
The above snippet also illustrates two other features, relative positioning and dimensioning of child elements. 

The **position** of child elements (_x_, _y_) is relative to the parent figure and given in pixels. When writing a **%** after one of the coordinates, we are denoting that the position is calculated as a proportion of the parent dimension (in the example, 50% corresponds to center horizontally). In these case, the range of valid values is within [0, 100]. Concerning **size**, one may write a **]** after the values to denote that the dimension is attached to the opposite end (right for width, bottom for height), implying that if the parent figure is redimensioned the child grows accordingly. 

### contains
Nodes may hold other nodes (containment). This is achieved by having a **contains** declaration that refers to a _containment reference_ of the node class, either in the top-level figure or in one of its child figures. The following snippet demonstrates an **invisible** child figure of _Entity_ node to hold its _attributes_.

```
node Entity rectangle {
	...
	child invisible {
		contains attributes;
		size 5] 5];
		position 5 35;
		layout vertical;
	}
}
```
This example also illustrates the **layout** declaration, which defines how the children of a figure are placed. In this example, we are defining that the contained elements are going to be organized vertically. 

Even if the _Entity_ node defines a placeholder for _Attribute_ objects, we haven't so far defined how these are represented. This is achieved by defining a separate **node** element for describing how _Attribute_ objects are depicted, as showed in the following snippet.
```
node Attribute label {
	text "- " name " : " type;
	size 0] 20;
	font 14;
	align left;
}
```
This example also illustrates how to combine static and dynamic content in the **text** value.

---
You may now continue to [[part 3|Tutorial-(part-3,-links-and-conditionals)]] of this tutorial.