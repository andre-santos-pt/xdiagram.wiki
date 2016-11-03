![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.png)

A link in a diagram connects two nodes, and there are two ways of defining links in Xdiagram. The simplest form is by referring to a _reference_ of a class, for instance, in our meta-model the reference _extends_ of class _Entity_ can be mapped to a link in this way. The other possibility is to represent certain objects as links, for instance, in our meta-model the objects of type _Association_ can be mapped to links. 

---

### link reference

In order to illustrate how a **reference** can be mapped to a diagram **link**, the following snippet contains a declaration that states that reference _extends_ of class _Entity_ is represented as a link. As with nodes, links have a few visual properties, such as **linestyle** and **foreground**, which are defined enclosed in the link declaration. Further, links may have several **decorator** children, which are figures as the ones of nodes. Decorators 
are attached at a given position [0-100]: at zero they are placed next to the link source, while at 100 they are placed next to the link target.
```
link reference Entity.extends {
	linestyle dashed;
	decorator triangle {
	 	position 100%;
		size 20 20;
	}	 
}
```


### link class

In order to illustrate how a **reference** can be mapped to a diagram **link**, the following snippet contains a declaration that states that the class _Association_ is represented as a link. In this case, we have to provide the **source** _containment reference_ that holds the objects, namely _associations_ of _Entity, as well as the **target** _unary reference_ owned by the link class that points to the connected object, namely _to_ of _Association_. In this way, the links are established between two _Entity_ objects (source and target have the same type). 
```
link class Association source Entity.associations target to {
	decorator label {
	 	position 50%;
		text name;
	}
}
```

### if 
Every visual property (size, colors, etc) may have a condition to determine **if** they are applied, in case the condition evaluates to true. So far, we only support simple equality (**=**) and inequality (**<>**) tests over the values of attributes of the class that is associated with the node or link. In the following snippet, we add another decorator to the previous link declaration that consists of a rhombus at the source of the link. Notice that its properties (background) have an associated condition, implying that the rhombus will have a different background depending on the value of _type_ (one of the three enum constants). 
```
link class Association source Entity.associations target to {
	...	
	decorator rhombus {
	 	position 100%;
		size 20 20;
		background black if type = COMPOSITION;
		background white if type = AGGREGATION;
		invisible if type = REFERENCE;
	}
}
```
This example also illustrated the **invisible** property, which implies that when the condition evaluates to true, the element is not visible. Therefore, in this case if the _Association_ _type_ is _REFERENCE_ then the rhombus will not be displayed.

---