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


###Factory (hudson e jenkins) - Adalberto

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

###Proxy (stapler e hudson/security) - Adalberto

***

##Behavioral
###Command (hudson/cli) - Ricardo

Hudson has a built-in CLI client that allows you to access Hudson from a script or from your shell. This is convenient for automation of routine tasks, bulk updates, trouble diagnosis, and so on.

#### Running CLI
  java -jar hudson-cli.jar [-s HUDSON_URL] command [options...] [arguments...]

####HUDSON_URL can be specified via the environment variable $HUDSON_URL and the -s switch can be omitted.

####The 'help' command will give you the list of the available commands, which depends on the server you are talking to. E.g.,

  java -jar hudson-cli.jar -s http://localhost:8080 help
####Or, in bash,

  export HUDSON_URL=http://localhost:8080
  java -jar hudson-cli.jar help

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
```


###Strategy (hudson e jenkins) - Ricardo
####<u>Intents</u>
* <br/>

####<u>Class Diagram</u>
![Strategy](

####<u>How to implement in Java</u>
```java
```

###Abstract
An abstract class is a class that is declared abstract—it may or may not include abstract methods. Abstract classes cannot be instantiated, but they can be subclassed.

An abstract method is a method that is declared without an implementation (without braces, and followed by a semicolon)
. <br/><br/>
You can see an example of this use, [here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/PluginManager.java), but it's not the only one class that we can see that in this project.<br/> 
(as you can see in the class diagram, bellow).
  
####<u>Intents</u>
* We use the keyword abstract to prevent it from being instantiated.
* You want to share code among several closely related classes.
* You want to declare non-static or non-final fields. This enables you to define methods that can access and modify the state of the object to which they belong. <br/>

####<u>Class Diagram</u>
![Singleton](http://i.stack.imgur.com/GDPOs.png)

####<u>How to implement in Java</u>
```
abstract class Vehicle{

  abstract void hank();

  // other attributes and methods

}
```