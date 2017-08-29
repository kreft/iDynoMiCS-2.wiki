---
title: "On iDynoMiCS XML initiation"
author: "Bastiaan Cockx"
output: html_document
---

*This document provides a brief introduction on proper object initiation and output from and to xml files.*

# Contents

- [Important classes and interfaces](#important-classes-and-interfaces)
- [Getting started](#getting-started "This is a good place to start")
- [What is the purpose of..](#what-is-the-purpose-of..)
- [Help with complicated structures](#help-with-complicated-structures)

# Important classes and interfaces

Initiate (instantiatable, dataIO):

- Instantiatable (interface)
- Instance
- XmlHandler

Xml-output and GUI editing (settable, utility):

- Settable (interface)
- Module
- Attribute
- ModuleSpec
- Helper

Referencing (referenceLibrary):

- XmlRef
- ClassRef
- AspectRef
- ObjectRef


# getting started

## initiate my object from xml

Implement the [Instantiatable](#instantiatable) interface, make sure to have an empty constructor and the method instantiate( Element, Settable ) implemented.

## output my object to xml

Implement the [Settable](#settable) interface, make sure all of your parameters handled by the setModule and getModule methods. Make sure that the parent settable includes "modelNode.add(myObject.getModule())" in it's getModule method.

## edit my object in the gui

Implement the [Settable](#settable) interface, make sure all of your parameters handled by the setModule and getModule methods. Make sure that the parent settable includes "modelNode.add(myObject.getModule())" in it's getModule method.

For object creation implement the [Instantiatable](#instantiatable) interface, make sure to have an empty constructor and the method instantiate( Element, Settable ) implemented. Make sure the parent settable includes "modelNode.addChildSpec("MyClass",requirement) in it's getModule method. Make sure that your instantiate method can handle *null* xml input as this is the default for object creation trough the gui. The XmlHanlder.obtainAttribute is there to simplify this process as it will look for the attribute in the received XML element and will ask the user for input if nothing is found (This is the default for creation from the gui).

## check-list

- Does my class actually implement the Settable and Instantiatable interface?
- Are all of my parameters handled by the setModule and getModule methods?
- Is my Class available in the ClassRef reference library?
- Make sure that your instantiate method can handle *null* xml input as this is the default for object creation trough the gui. The XmlHanlder.obtainAttribute is there to simplify this process as it will look for the attribute in the received XML element and will ask the user for input if nothing is found (this is also an efficient way of handling broken or incomplete protocol files).
- Does the xml output contain all variable/settable information and am I able to restart from the model output?

# What is the purpose of..

## Initiation (instantiatable):

### Instantiatable


The Instantiatable interface provides an easy and generalised way to get a new instance of an object from basic textual input like a String or XML node. The interface comes together with the Instance class which holds a collection of static methods to be used with Instantiatable objects. This paradigm uses the ` .newInstance() ` method of ` Class ` and thus **must have an empty constructor** available ` public YourClass( ) { /* create a minimal object without input arguments */ } `.

#### the instantiate method

Following the empty constructor call, the instantiate method (interface) will be called. This method passes an xmlElement associated with the object and the parent Settable of the object. Note that this method is also called when your object is newly created from the gui. In this scenario the xmlElement will be ` null `. You need to activly check this scenario in your instantiate method and provide a fitting solution by:

- Setting default values for you parameters.
- Querying the user for essential parameters.

It is good practice to set default values in all cases where it is possible for the user to later change the value. This prefents over querying of the user when using the gui. The [XmlHandler](#xmlhandler) class provides a bundle of usefull methods that allow you to obtain parameters from xml or user in one go (depending on wheter the parameter is given through xml). Note that even if a simulation is loaded from xml your instantiate method should still query the user when essential parameters are missing.

In many cases objects are stored within an container class and for proper object initiation the object needs to be added to this class. In order to facilitate this the parent (implementing the Settable interface) is passed. Note that in some scenarios the parent is also required to properly remove an object from the simulation, see [removeModule](#removeModule) and [the Settable interface](#settable-interface). 

#### summorizing
Thus be aware of the two steps: 1 empty constructor, 2 instantiate method where all the actual instantiation work is done. By default instantiate should check whether the parameter is provided trough xml, if not, the method should either use the default parameter or query the user for input. The [XmlHandler](#xmlhandler) class provides standard methods to do this.


``` java
public class YourClass implements Instantiatable
{ 
  /* Empty constructor */
  public YourClass( ) { ... }
 
  /* Init from xml element */
  public void instantiate( Element xmlElement, Settable parent ) { ... }
}
```


### Instance

#### Do not override Instance.getNew(...)

One common mistake is overriding of getNew methods for classes that implement the Instantiatable interface. _NEVER do this!_ In Java one cannot override static methods. A result of trying to override getNew is that the behavior of the object becomes unpredictable since now the getNew method will behave different depending on from where it is called.

_NOTE: in order to prevent overriding of the getNew method it was moved from the Instantiatable interface (as default methods) to its own class (Instance)._

``` java
@Override
public static Object getNew( ... ) { /* NEVER do this!!! */ }
```


### XmlHandler

XmlHandler provides a collection of methods to easily interact with xml files and/or the user. In a default scenario the ` XmlHandler.obtainAttribute( ... ) ` method is used for any input argument. This group of method attempts to obtain the value of the specified attribute, but it will query the user if the attribute is not specified. This will result in a dialog box when in GUI mode or a console query when in console mode. Please do not use the Java default element.getAttribute( ... ) method as this method will return *null* if the attribute is not specified and may result in a crash.

` XmlHandler.obtainBoolean( ... ) ` is very similar to the obtainAttribute method but it will only accept true / false input and it returns a boolean.

## Xml-output and GUI editing, settable package (formerly nodeFactory):

The settable package contains a common interface (Settable) and a couple of classes that form the basis of the fundemental model input and output. Notice how, like the xml file, the model follows a tree like structure. This structure, although in some cases simplified (not every intermediate node allows for user interaction), is preserved in the model input and output. The iDynoMiCS Simulator forms the root and thus has no parent node. All other modules branch of as child modules from the simulator or child modules of its child modules (etc.).

### Module

Module objects represent nodes in the model structure. The module is what links the individual parts of the simulator to the user input and output. A module is allways associated with an object implementing the [Settable interface](#settable-interface). The module is what is produced by the settable object when information of the object is obtained ( `Settable.getModule()` ) and what is read by the settable object when changes have been made by the user through the gui ( `Settable.setModule( Module myModule )` ).

The module contains the following information about the settable object, these fields must be set:

__settableObject__: The object the Module is associated with.

__constructables__: A list of constructable child module specifications ([ModuleSpec](#modulespec)). Defines what kind of tree structure branches are allowed. Note that for some objects both a _base_ class and a number of classes extending this base class is defined (For example the classes extending ProcessManager). Add specifications for child modules with ` addChildSpec( ... ) `. All objects constructable from the gui (thus in this list) must implement the [instantiatable](#instantiatable) interface.

__childModules__: Modules that have been registered as *child* of this module (Tree structure branches). Child modules can be added with ` add( Module myChildModule ) `, note that child modules are also added via the ` constructChild(String childReference ) ` method. This method is called when the user clicks the 'add' button in the gui.

__attributes__: List of [Attribute](#attribute) objects, each attribute represents one settable property of the object. For example the attribute "outputfolder" of the Simulator class holds the root output location of this simulation in String format. Add an attribute with ` add( Attribute myAttribute ) `, obtain an attribute with ` getAttribute( String attribute ) `.

### Attribute

Objects of the Attribute class contain settable (and outputable) parameters. For example the attribute "outputfolder" of the Simulator class holds the root output location of this simulation in String format. This attribute will be outputted to xml ` <simulation outputfolder="./myFolder" ... ` when the xmlWriter makes the getXML() call. Yet it is also the object the user interacts with via the gui. The gui will set its field value calling ` myAttribute.getValue() ` and will update it with ` setValue( String value ) `. Notice that user input from the gui is always delivered as String.

The Attribute class has a couple of fields important to take notice of:

__tag__: the xml tag of the object, this should be identical to the tag ` instantiate( ... ) ` method looks for when it is setting the parameter from xml. Make use of the XmlRef reference library for consistent naming troughout the framework ` XmlRef.myTag `

__value__: the value of the parameter (String format).

__options__: When only a limited number of options is allowed, the elegible options are specified here. Set to ` null ` if any value is allowed.

__editable__: Can be set to false if the parameter cannot be edited after the object has been initiated (for example the Shape class)

Add an attribute with ` add( Attribute myAttribute ) `, obtain an attribute with ` getAttribute( String attribute ) `.

Attributes should be created whenever the Module is obtain throug the ` getModule() ` method of the [Settable](#settable) interface. For example the timestep attribute:

``` java
/* time step size */
modelNode.add(new Attribute(XmlRef.timerStepSize, 
		String.valueOf(this._timerStepSize), null, true ));
```

The same attribute should then be obtained and set in the ` setModule( Module myModule ) ` method of the same Settable object.

``` java
/* time step size */
this.setTimeStepSize( Double.valueOf(  
		myModule.getAttribute( XmlRef.timerStepSize ).getValue() ) );
```

Note that attribute values are always in String format and thus need to be converted to their native object class if applicable.

### ModuleSpec

The moduleSpec holds information about an instantiatable class and if applicable a set of classes that extend an instantiable class. It is used to dictate what kind of child objects may be created through the gui (For example: SpatialGrid for the Solutes node (Solutes is an obligate child module of the environment container). The childSpec object is created by the [Module](#module) object directly when the `module.addChildSpec( ... )` method is called. At least the class reference and the child modules `Requirements` need to be provided when this method is called. Optionally an additional array of class references (Of classes that extend the main class) can be supplied. This is usefull if the child is abstract with a number of non-abstract options (for example processManagers).

``` java
myModule.addChildSpec( ClassRef.processManager, 
				Helper.collectionToArray( ProcessManager.getAllOptions() ), 
				Module.Requirements.ZERO_TO_MANY );
```

### Settable (interface)

The settable interface is to be implemented by any class that can be set by the user (either trough xml or the graphical user interface). Note though that the interface is also used to obtain information from the class. This information is used to fill in user interface fields with the current values and to write out the current model state to the xml file.

#### Methods

#####__getModule__
The ` getModule() ` method must return a new object of the [Module](#module) class. Please read the [Module](#module), [Attribute](#attribute) and [ModuleSpec](#moduleSpec) sections for a complete overview of how to design your getModule method implementation.

The Shape getModule() method gives a short example of the getModule() implementation.

``` java
public Module getModule()
{
		/* Create a new Module */
		Module modelNode = new Module( XmlRef.compartmentShape, this );
		/* Set the requirement */
		modelNode.setRequirements( Requirements.EXACTLY_ONE );
		/* Add the attributes, note the Shape class is not editable thus set
		 * editable to false */
		modelNode.add( new Attribute(XmlRef.classAttribute, 
										this.getName(), null, false ) );
		/* Add the child modules */
		for ( Dimension dim : this._dimensions.values() )
			if(dim._isSignificant)
				modelNode.add( dim.getModule() );
		/* NOTE: no constructible child modules for this class thus no 
		 * addChildSpec */
		return modelNode;
}
``` 

#####__setModule__
The ` setModule() ` method is used to update the current state of the Settable object. Implementation of this method is not obligate as a module node may have no settable parameters at all (as is the case with previous example from the Shape class). In this scenario the Settable default `setModule() ` method is called. This method simply calls the ` setModule() ` method of the child modules.

However, when there are settable parameters make sure to: (1) update all object parameters with the values from the Module attributes, (2) set all child modules. The ProcessManager ` setModule( ... ) ` is a clear example of how to implement this:

``` java
public void setModule(Module node) 
{
		/* Set the name */
		this._name = node.getAttribute( XmlRef.nameAttribute ).getValue();

		/* Set the priority */
		this._priority = Integer.valueOf( node.getAttribute( 
				XmlRef.processPriority ).getValue() );

		/* Set the timestep */
		this._timeStepSize =  Double.valueOf( node.getAttribute( 
				XmlRef.processTimeStepSize ).getValue() );

		/* Set the time for the first step from now */
		this._timeForNextStep = Double.valueOf( node.getAttribute( 
				XmlRef.processFirstStep ).getValue() );
		
		/* Set any potential child modules, this can be done by calling the Settable
		interface default setModule method. */
		Settable.super.setModule(node);
}
```

#####__removeModule__
This method is called when the delete button in the gui is pressed. This method should remove the object from the simulation. If the removal of your objects needs to be performed by an ambigious container class (such as a Reaction object which can be set within the environment container or within an Agent(species) the [getParent](#getParent) can be used to identify how removal can proceed.

``` java 
public void removeModule(String specifier)
{
  if ( this.getParent() instanceof EnvironmentContainer)
     ( (EnvironmentContainer) this.getParent() ).deleteReaction(this);
...
```

Obviously when the parent module is not ambigious the call can be made directly, see for instance compartment removal:

``` java
public void removeModule(String specifier)
{
		Idynomics.simulator.removeCompartment(this);
}
```

#####__getParent__

Return the parent Settable object. Note this means the parent needs to be stored, set the field to protected.

#####__setParent__

`setParent( Settable parent ) ` Should set the parent Settable object for this object.

#####__defaultXmlTag__

Return the defaultXmlTag, note use a reference from the [XmlRef](#xmlRef) here. ` XmlRef.myTag `.

## Referencing (referenceLibrary):

### XmlRef

holds the naming of all XML tags and attributes, one structured place to add or make changes to how xml [element nodes](http://www.w3schools.com/xml/dom_nodes.asp) and [attributes](http://www.w3schools.com/xml/xml_attributes.asp) are called in the protocol or output file.

In the following example the naming convention of myNode and myAttribute would be stored in the XmlRef.

``` xml
<myNode myAttribute="value" />
```

This could by stored as follows:

``` java

public final static String myModule = "myNode";

public final static String myProperty = "myAttribute";

```

Please do __not__ specify xml node naming anywhere else in iDynoMiCS.

### ClassRef

The ClassRef keeps references to any class that can be instantiated from a protocol file. One of the biggest perks of this reference library is that it allows for refactoring without having to update any assignments and thus all protocol files should continue to work.

### AspectRef

The AspectRef contains the default naming convention used for aspects. This naming should be used by default and is what is used by the user in the protocol-file or gui. Even though you should always use the standard naming convention in your code note that it is still possible for the user to overwrite the naming.

Because we want to facilitate full flexibility we need to handle aspect renameing appropriatly, we can do this by implementing the redirectable interface.

When implementing the redirectable interface make sure to obtain and redirect any potential redirections as follows:

```java
this.redirect(xmlElem);
```

When the redirectable interface is implemented (and the previous line is included in the initiation method) the user can redirect aspect callss to aspects with different naming, if the apsect naming is stored in public fields of the class.

```java
public String MASS = AspectRef.agentMass;
```

Adding a simple fields attribute to the xml node will be sufficient for rederiction.

```xml
<object fields="MASS=alternative_mass_name,OTHER_PROPERTY=other_name">
```

Note that the default method to obtain an aspect remains as follows:

```java
aspectOwner.get(this.MASS);
```

### ObjectRef

# Help with complicated structures
