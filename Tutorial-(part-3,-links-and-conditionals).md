![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.png)

A link in a diagram connects two nodes, and there are two ways of defining links in Xdiagram. The simplest form is by referring to a _reference_ of a class, for instance, in our meta-model the reference _extends_ of class _Entity_ can be mapped to a link in this way. The other possibility is to represent certain objects as links, for instance, in our meta-model the objects of type _Association_ can be mapped to links. 

---

### link reference

In order to illustrate how a **reference** can be mapped to a diagram **link**, the following snippet contains a declaration that states that reference _extends_ of class _Entity_ is represented as a link. As with nodes, links have a few visual features, such as **linestyle** and **foreground**, which are defined enclosed in the link declaration. Further, links may have several **decorator** children, which are figures as the ones of nodes. Decorators 
are attached at a given position [0-100]: at zero they are placed next to the link source, while at 100 they are placed next to the link target.
```
link reference Entity.extends {
	linestyle dashed;
	foreground black;
	decorator 100% triangle {
		size 20 20;
	}	 
}
```


### link class
```
link class Association source Entity.associations target to {
	decorator 50% label {
		text name;
	}
}
```

### if 
_conditional features_

```
link class Association source Entity.associations target to {
	...	
	decorator 0% rhombus {
		size 20 20;
		background black if type = COMPOSITION;
		background white if type = AGGREGATION;
		invisible if type = REFERENCE;
	}
}
```