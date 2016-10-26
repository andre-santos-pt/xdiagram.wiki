This is a tutorial for experimenting with Xdiagram. We'll use an existing Ecore project, whose model represents a simplified version of a conceptual model. The following figure presents a diagrammatic view of the Ecore model.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.png)

----
1 Import the our example [Ecore project](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualModelEclipseProj.zip) into your workspace.

2 Select the **.ecore** file on the project, and create a new Xdiagram project.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj0.png)

Select the Xdiagram project from the _Xdiagram_ category.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj1.png)

Select the root class of the diagram, namely _Package_. 

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj2.png)

3 The specification of the diagram is on the generated **.xdia** file, which we will progressively complete.

```
metamodel {
	plugin-id "pt.iscte.xdiagram.examples.conceptualmodel.ecore"
	ecore-file "model/conceptualmodel.ecore"
}

diagram Package {

}
```
----
### metamodel
The header **metamodel** is mandatory and relates to the Ecore model. The **plugin-id** refers to the id of the plugin that contains the Ecore model for which we are defining a diagram. The **ecore-file** is the relative path inside that plugin to the **.ecore** file. 
- This information has to be accurate given that it will be used to bind the Xdiagram elements to the Ecore model.
- Primarily, Xdiagram will try to load the .ecore from the workspace, by matching project name with **plugin-id** and locating the Ecore model according to **ecore-file**. This will be the typical case in development settings where both the Ecore and Xdiagram models are co-located in the workspace.
- When running the diagram editors, the Ecore model is locaced the workbench by plugin id.

### diagram
Immediately after the **metamodel** header, we have to define the **diagram** element . This is a single element that has to be defined in every Xdiagram specification. In our example, _Package_ is the root class, implying that an instance of the diagram represents an instance of _Package_. 

A diagram holds objects, whose type have to be compatible with one of the _containment references_ of the root class. This is defined through the **contains** primitive. In our example, _Package_ has only one containment reference _entities_ to hold _Entity_ objects, which we'll use here.  
```
diagram Package {
   contains entities;
}
```
We could have multiple **contains** declarations, as long as they have different types, and that those types are not compatible with each other.

### node
```
node Entity rectangle {
	size 200 100 resizable;
	corner 20;
	background lightgray;
}
```

### node.child

```
node Entity rectangle {
	...	
	child label {
		position 50% 15;
		text edit:name;
		size 150 15;
		font 16;
	}
	child hline {
		position 0 30;
		size 0];
	}	
}
```




### _node containment_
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

node Attribute label {
	size 10] 20;
	text "- " edit: name " : " type;
	font 14;
	align left;
}
```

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
