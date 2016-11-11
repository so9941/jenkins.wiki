# Design Patterns

In this page we will show which design patterns that we found in the Jenkin's project. For each pattern, we will explain it, show how we saw that on code and how to implement it in Java, that is the main programming language in Jenkins. <br/> <br/>
[Here](https://github.com/so9941/jenkins/tree/master/core/src/main/java), is where you can see all design patterns that this project contains. <br/> <br/>

***

##Creational
###Singleton
The Singleton Pattern defines a getInstance operation which exposes the unique instance which is accessed by the clients. getInstance() is is responsible for creating its class unique instance in case it is not created yet and to return that instance. <br/><br/>
You can see an example of this use, [here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/lifecycle/Lifecycle.java), but it's not the only one class that we can see that in this project.<br/> 
In that class, it is possible to view that it has a get() method that returns the single instance of the Lifecycle object, and it's how the Singleton pattern works. In that case, the Singleton class is called Lifecycle instead of Singleton (as you can see in the class diagram, bellow).
  
####<u>Intents</u>
* Ensure that only one instance of a class is created
* Provide a global point of access to the object. <br/>

####<u>Class Diagram</u>
![Singleton](https://s11.postimg.org/xhq9cz7j7/singleton.png)

####<u>How to implement in Java</u>
```java
class Singleton{
private static Singleton instance;
	private Singleton()
	{
		...
	}

	public static synchronized Singleton getInstance()
	{
		if (instance == null)
			instance = new Singleton();

		return instance;
	}
	...
	public void doSomething()
	{
		...	
	}

}

```


###Factory Method

Exposes a method for creating objects, allowing subclasses to control the actual creation process.

The participants classes in this pattern are:

* Product defines the interface for objects the factory method creates.
* ConcreteProduct implements the Product interface.
* Creator(also refered as Factory because it creates the Product objects) declares the method FactoryMethod, which returns a Product object. May call the generating method for creating Product objects
* ConcreteCreator overrides the generating method for creating ConcreteProduct objects

All concrete products are subclasses of the Product class, so all of them have the same basic implementation, at some extent. The Creator class specifies all standard and generic behavior of the products and when a new product is needed, it sends the creation details that are supplied by the client to the ConcreteCreator. Having this diagram in mind, it is easy for us now to produce the code related to it.

You can see an example of this use, [here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/console/ConsoleAnnotatorFactory.java), but it's not the only one class that we can see that in this project.

####<u>Intents</u>

* Defines an interface for creating objects, but let subclasses to decide which class to instantiate
* Refers to the newly created object through a common interface

####<u>Class Diagram</u>
[[https://s16.postimg.org/418zxmt1h/factory.png]]

####<u>How to implement in Java</u>


```java
public interface Product { … }

public abstract class Creator 
{
	public void anOperation() 
	{
		Product product = factoryMethod();
	}
	
	protected abstract Product factoryMethod();
}

public class ConcreteProduct implements Product { … }

public class ConcreteCreator extends Creator 
{
	protected Product factoryMethod() 
	{
		return new ConcreteProduct();
	}
}

public class Client 
{
	public static void main( String arg[] ) 
	{
		Creator creator = new ConcreteCreator();
		creator.anOperation();
	}
}

```

***


##Structural
###Adapter 
In software engineering, the adapter pattern is a software design pattern that allows the interface of an existing class to be used as another interface. It is often used to make existing classes work with others without modifying their source code.<br/><br/>
You can see an example of this use in this project. It has an interface [BuildListener] (https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/model/BuildListener.java) with two void methods (_started_ and _finished_), and the [BuildListenerAdapter]( https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/util/BuildListenerAdapter.java) class that _implements_ that interface and _overrides_ _started_ and _finished_ methods.  <br/> 
  
####<u>Intents</u>
* Converts the interface of a class into another interface clients expect.
* Adapter lets classes work together, that could not otherwise because of incompatible interfaces.
</br>

####<u>Class Diagram</u>
![Singleton](https://s17.postimg.org/q89xjnx4f/adapter.png)

####<u>How to implement in Java</u>
```java
public class Adaptee {
 public void print(String s) {
  System.out.println(s);
 }
}

public interface Target {
 void printList(ArrayList < String > list);
}

public class Adapter implements Target {
 public void printList(ArrayList < String > list) {
  //Converting ArrayList<String> to String so that we can pass String to 
  // adaptee class String listString = ""; 
  for (String s: list) {
   listString += s + "\t";
  }
  // instantiating adaptee class 
  Adaptee printString = new PrintString();
  ps.print(listString);
 }
}

public class AdapterDesignPatternMain {
 public static void main(String[] args) {
  ArrayList < String > list = new ArrayList < String > ();
  list.add("one");
  list.add("two");
  list.add("three");
  Adapter pl = new Adapter();
  pl.printList(list);
 }
}
```

###Decorator

The Decorator pattern applies when there is a need to dynamically add as well as remove responsibilities to a class, and when subclassing would be impossible due to the large number of subclasses that could result. <br/><br/>
It is possible to see an example of this pattern in this project. It has an interface ([ExtensionPoint](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/ExtensionPoint.java)), that is implemented (_implements_) by a simple class ([LabelAtomProperty](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/labels/LabelAtomProperty.java), for example) and by an abstract class ([PageDecorator](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/PageDecorator.java)). [FrameOptionsPageDecorator](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/security/FrameOptionsPageDecorator.java) and [AdministrativeMonitorsDecorator](https://github.com/so9941/jenkins/blob/96ec7a267e0efba2ec99590c871db0940e35920f/core/src/main/java/jenkins/management/AdministrativeMonitorsDecorator.java) are two examples of classes that _extends_ PageDecorator. Clearly this is an example of Decorator pattern because the interface and all classes referred, originate a similar class diagram as shown bellow.

####<u>Intents</u>
* The intent of this pattern is to add additional responsibilities dynamically to an object.

####<u>Class Diagram</u>
![Decorator](https://s12.postimg.org/5qou9fm31/decorator2.png)

####<u>How to implement in Java</u>
```java
// The A interface class
public interface A{
    public void draw(); // Draws A
    public String getA(); // Returns a String related to A
}

class SimpleA implements A{
    public void draw() {
        // Draw A
    }

    public String getA() {
        return "simple A";
    }
}

// abstract decorator class - it implements A
abstract class ADecorator implements A{
    protected A AToBeDecorated; // A being decorated

    public ADecorator (A aToBeDecorated) {
        this.aToBeDecorated = aToBeDecorated;
    }
    public void draw() {
        aToBeDecorated.draw(); //Delegation
    }
    public String getA() {
        return aToBeDecorated.getDescription(); //Delegation
    }
}

// The first concrete decorator which adds a functionality (named func)
class FuncDecorator extends ADecorator {
    public FuncDecorator (A aToBeDecorated) {
        super(aToBeDecorated);
    }

    @Override
    public void draw() {
        super.draw();
        drawFunc();
    }

    private void drawFunc() {
        // Draw the funcionality (func)
    }

    @Override
    public String getA() {
        return super.getA() + ", including a new funcionality (1)";
    }
}

// The second concrete decorator which adds a functionality (named func2)
class Func2Decorator extends ADecorator {
    public Func2Decorator (Window aToBeDecorated) {
        super(aToBeDecorated);
    }

    @Override
    public void draw() {
        super.draw();
        drawFunc2();
    }

    private void drawFunc2() {
        // Draw the funcionality (func2)
    }

    @Override
    public String getA() {
        return super.getA() + ", including a new funcionality (2)";
    }
}
```

###Proxy

Sometimes we need the ability to control the access to an object. For example if we need to use only a few methods of some costly objects we'll initialize those objects when we need them entirely. Until that point we can use some light objects exposing the same interface as the heavy objects. These light objects are called proxies and they will instantiate those heavy objects when they are really need and by then we'll use some light objects instead.

This ability to control the access to an object can be required for a variety of reasons: controlling when a costly object needs to be instantiated and initialized, giving different access rights to an object, as well as providing a sophisticated means of accessing and referencing objects running in other processes, on other machines.

You can see an example of this use, [here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/ProxyConfiguration.java), but it's not the only one class that we can see that in this project.<br/>

####<u>Intents</u>
* The intent of this pattern is to provide a “Placeholder” for an object to control references to it.

####<u>Class Diagram</u>
[[https://s16.postimg.org/vjz683jo5/proxy.png]]


####<u>How to implement in Java</u>
The next example is how to implement the above class diagram.
Consider an image viewer program that lists and displays high resolution photos. The program has to show a list of all photos however it does not need to display the actual photo until the user selects an image item from a list.

The code below shows the Image interface representing the Subject.
The interface has a single method showImage() that the Concrete Images must implement to render an image to screen.
```java
package proxy;

/**
 * Subject Interface
 */
public interface Image {

	public void showImage();
	
}
```

The code below shows the Proxy implementation, the image proxy is a virtual proxy that creates
and loads the actual image object on demand, thus saving the cost of loading an image into memory
until it needs to be rendered:
```java
package proxy;

/**
 * Proxy
 */
public class ImageProxy implements Image {

	/**
	 * Private Proxy data 
	 */
	private String imageFilePath;
	
	/**
	 * Reference to RealSubject
	 */
	private Image proxifiedImage;
	
	
	public ImageProxy(String imageFilePath) {
		this.imageFilePath= imageFilePath;	
	}
	
	@Override
	public void showImage() {

		// create the Image Object only when the image is required to be shown
		
		proxifiedImage = new HighResolutionImage(imageFilePath);
		
		// now call showImage on realSubject
		proxifiedImage.showImage();
		
	}

}
```

The code below displays the RealSubject Implementation, which is the concrete
and heavyweight implementation of the image interface.
The High resolution image, loads a high resolution image from disk, and renders
it to screen when showImage() is called.
```java
package proxy;

/**
 * RealSubject
 */
public class HighResolutionImage implements Image {

	public HighResolutionImage(String imageFilePath) {
		
		loadImage(imageFilePath);
	}

	private void loadImage(String imageFilePath) {

		// load Image from disk into memory
		// this is heavy and costly operation
	}

	@Override
	public void showImage() {

		// Actual Image rendering logic

	}

}

```

***

##Behavioral
###Command

Command design pattern encapsulates commands (method calls) in objects allowing us to issue requests without knowing the requested operation or the requesting object. Command design pattern provides the options to queue commands, undo/redo actions and other manipulations. </br></br>

It is possible to see an example of this pattern in this project. It has an abstract class named [CLICommand](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/cli/CLICommand.java) that implements an interface ([ExtensionPoint](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/ExtensionPoint.java)). This CLICommand acts like the _Command_ (shown bellow on class diagram). Exists a class named [LogoutCommand](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/cli/LogoutCommand.java) (ConcreteCommand) that _extends_ CLICommand and all methods are override. This class uses a [ClientAuthenticationCache](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/cli/ClientAuthenticationCache.java) object and this is the _Receiver_. </br>

####<u>Intents</u>
* Encapsulates a request in an object
* Allows the parameterization of clients with different requests
* Allows saving the requests in a queue<br/>

####<u>Class Diagram</u>
![Command](https://s18.postimg.org/j1bgfpml5/command.png)

####<u>How to implement in Java</u>
```java
//Command
public interface Command{
  public void execute();
}


//Concrete Command
public class ConcreteCommand implements Command{

  Receiver receiver;
  public ConcreteCommand(Receiver receiver){
    this.receiver = receiver;
  }
  public void execute(){
    receiver.func();
  }
}

//Concrete Command 2
public class Concrete2Command implements Command{

  Receiver receiver;
  public Concrete2Command(Receiver receiver){
    this.receiver = receiver;
  }
  public void execute(){
    receiver.func2();
  }
}

//Receiver
public class Receiver{
  private boolean on;
  public void func(){
    on = true;
  }
  public void func2(){
    on = false;
  }
}

//Invoker
public class Invoker{
  private Command command;
  public void setCommand(Command command){
    this.command = command;
  }
  public void func3(){
    command.execute();
  }
}

//Client to use the invoker
public class Client{
  public static void main(String[] args)    {
    Client client = new Client();
    Receiver receiver = new Receiver();
    Command concreteC = new ConcreteCommand(receiver);
    Command concrete2C = new Concrete2Command(receiver);
    //concrete command - 1
    client.setCommand(concreteC);
    client.func3();
    //concrete command - 2
    client.setCommand(concrete2C);
    client.func3();
  }
}
```


###Strategy
There are common situations when classes differ only in their behavior. For this cases is a good idea to isolate the algorithms in separate classes in order to have the ability to select different algorithms at runtime. <br/><br/>

This project has at least an example of this pattern. It has an interface ([PluginStrategy](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/PluginStrategy.java)) like IStrategy (bellow in the diagram). It has one class ([ClassicPluginStrategy](https://github.com/so9941/jenkins/blob/57fc2185da383e904a2a714f2d945426a92bfc3e/core/src/main/java/hudson/ClassicPluginStrategy.java)) that _implements_ this interface (PluginStrategy), like ConcreteStartegyA for example. And at least, it has one class ([PluginManager](https://github.com/so9941/jenkins/blob/96ec7a267e0efba2ec99590c871db0940e35920f/core/src/main/java/hudson/PluginManager.java)) that has an instance of PluginStrategy (private final PluginStrategy strategy) that is used in some methods and constructor of this class, like Context (class diagram).<br/>

####<u>Intents</u>
* Defines a family of algorithms, encapsulate each one, and make them interchangeable. 
* Strategy lets the algorithm vary independently from clients that use it.
<br/>

####<u>Class Diagram</u>
![Strategy](https://s21.postimg.org/gqk5fdrtj/strategy.png)

####<u>How to implement in Java</u>
```java
public interface IStrategy {
 public int func();
}

public class ConcreteAbstractA implements IStrategy {
 public int func() {
  System.out.println("ConcreteAbstractA");
  return 1;
 }
}

public class ConcreteAbstractB implements IStrategy {
 public int func() {
  System.out.println("ConcreteAbstractB");
  return 0;
 }
}

public class Context {
 IStrategy strategy;
 String name;

 public Context(String name) {
  this.name = name;
 }

 public void setstrategy(IStrategy strategy) {
  this.strategy = strategy;
 }

 public IStrategy getstrategy() {
  return strategy;
 }

 public void func2() {
  System.out.println("func2");
  int command = strategy.func();
 }

 public String getName() {
  return name;
 }

 public void setName(String name) {
  this.name = name;
 }
}
```