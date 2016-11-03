# Tutorial
This is a tutorial that goes through the main features of Xdiagram.
- part 1, project creation and setup (this page)
- [[part 2|Tutorial-(part-2,-diagram-and-nodes)]], diagrams and nodes
- [[part 3|Tutorial-(part-3,-links-and-conditionals)]], links and conditionals

You can find the complete source of this example [here](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualmodel.xdia) (with a bit additional content).

----
1 We'll use an existing Ecore project, whose model represents a simplified version of a conceptual model.Import our example [Ecore project](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/conceptualModelEclipseProj.zip) into your workspace.

2 Select the **.ecore** file on the project, and create a new Xdiagram project.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj0.png)

3 Select the Xdiagram project from the _Xdiagram_ category.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj1.png)

4 Select the root class of the diagram, namely _Package_. 

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newproj2.png)

5 The wizard creates a project that wires Xdiagram and Graphiti, through a few extension points (plugin.xml), which you should not need to edit those. The project does not generate any code. The specification of the diagram is to be given in the generated **.xdia** file, which we will progressively complete in this tutorial.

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
The header **metamodel** is mandatory and relates to the Ecore model. The **plugin-id** refers to the id of the plugin that contains the Ecore model for which we are defining the diagram. The **ecore-file** is the relative path within that plugin to the Ecore file (**.ecore**). 
- This information has to be accurate given that it will be used to bind the Xdiagram elements to the Ecore model. Broken links will result in compilation errors.
- Primarily, Xdiagram will try to load the .ecore from the workspace, by matching project name with **plugin-id** and locating the Ecore model according to **ecore-file**. This will be the typical case in development settings where both the Ecore and Xdiagram models are co-located in the workspace. Otherwise, when running the diagram editors, the Ecore model is located by plugin id.

---
At this point you should be able to launch an Eclipse instance that includes both plugins (ecore and xdiagram project).

1 Create a new project.

2 Create a new (Graphiti) diagram file on that project.

![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newdiagram0.png)

The diagram type _conceptualmodel_ should be available from the list.
![](https://dl.dropboxusercontent.com/u/15417404/xiagram/www/newdiagram1.png)

---
You may now continue to the [[part 2|Tutorial-(part-2,-diagram-and-nodes)]] of this tutorial.

