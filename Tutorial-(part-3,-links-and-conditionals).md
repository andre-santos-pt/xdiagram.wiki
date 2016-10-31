### link reference
```
link reference Entity.extends {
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