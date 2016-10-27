# Tutorial
This is a tutorial that goes through the main features of Xdiagram.  
----
1 We'll use an existing Ecore project, whose model represents a simplified version of a conceptual model.Import our example [Ecore project](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualModelEclipseProj.zip) into your workspace.

2 Select the **.ecore** file on the project, and create a new Xdiagram project.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj0.png)

Select the Xdiagram project from the _Xdiagram_ category.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj1.png)

Select the root class of the diagram, namely _Package_. 

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj2.png)

3 The specification of the diagram is on the generated **.xdia** file, which we will progressively complete in this tutorial.

```
metamodel {
	plugin-id "pt.iscte.xdiagram.examples.conceptualmodel.ecore"
	ecore-file "model/conceptualmodel.ecore"
}

diagram Package {

}
```
----
The following code snippets will have hard links to the elements of an Ecore model. The following figure presents a diagrammatic view of the selected Ecore model for which we are going to define a diagram. 

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.png)

----
### metamodel
The header **metamodel** is mandatory and relates to the Ecore model. The **plugin-id** refers to the id of the plugin that contains the Ecore model for which we are defining the diagram. The **ecore-file** is the relative path within that plugin to the Ecore file (**.ecore**). 
- This information has to be accurate given that it will be used to bind the Xdiagram elements to the Ecore model. Broken links will result in compilation errors.
- Primarily, Xdiagram will try to load the .ecore from the workspace, by matching project name with **plugin-id** and locating the Ecore model according to **ecore-file**. This will be the typical case in development settings where both the Ecore and Xdiagram models are co-located in the workspace. Otherwise, when running the diagram editors, the Ecore model is located by plugin id.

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
The first items enclosed in the **node** declaration are the visual features of the referred figure, such as **size** (in pixels: _width_ _height_), **background** color, etc. Not all figures have the same features, for instance, only the **rectangle** figure has the **corner** feature for defining round corners (as shown in the example). One may use **invisible** figures, which are particularly useful to form a composition of regular figures.

### child
Nodes may contain **child** figures, which are defined after the enumeration of visual features. These child figures will be contained in the parent figure of the node. The enclosed declarations of child elements are given in the same manner as in **node**. The attributes of class that the node is representing may be referred in the features of both the top-level child figures. The following example demonstrates a child figure of the _Entity_ node, namely a **label** for the entity name. The label **text** display the value of the attribute _name_ of _Entity_.
```
node Entity rectangle {
	...	
	child label {
		position 50% 15;
		text name;
		size 0] 15;
		font 16;
	}
}
```
The above snippet also illustrates two other features, relative positioning and dimensioning of child elements. 

The **position** of child elements (_x_, _y_) is relative to the parent figure and given in pixels. When writing a **%** after one of the coordinates, we are denoting that the position is calculated as a proportion of the parent dimension (in the example, 50% corresponds to center horizontally). In these case, the range of valid values is within [0, 100]. Concerning **size**, we may write a **]** after the values to denote that the dimension is attached to the opposite end (right for width, bottom for height), implying that if the node is redimensioned the child grows accordingly. 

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
	text "- " edit: name " : " type;
	size 10] 20;
	font 14;
	align left;
}
```
This example also illustrates how to combine static and dynamic content in the **text** value.

### link reference
```
link reference Entity.extends {
	foreground black;
	decorator 100% triangle {
 		foreground black;
 		background white;
		size 20 20;
	}	 
}
```


### link class
```
link class Association source Entity.associations target to {
	decorator 0% rhombus {
		size 20 20;
		background black if type = COMPOSITION;
		background white if type = AGGREGATION;
		invisible if type = REFERENCE;
	}
	decorator 50% label {
		text name;
	}
	decorator 85% label {
		text cardinality;
		font 16;
	}	
	decorator 100% arrow {
		invisible if type <> REFERENCE;
		size 10 10;
	}
}
```

### _conditional features_

**if** and **invisible**
```
node Entity rectangle {
	...	
	child label {
		text "<<abstract>>";
		position 50% 0;
		size 150 15;
		invisible if abstract = false;	
	}
}
```

```
link class Association source Entity.associations target to {
	...	
	decorator 0% rhombus {
		size 20 20;
		background black if type = COMPOSITION;
		background white if type = AGGREGATION;
		invisible if type = REFERENCE;
	}
	decorator 100% arrow {
		invisible if type <> REFERENCE;
		size 10 10;
	}
}
```
