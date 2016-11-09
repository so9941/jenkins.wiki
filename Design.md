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
###Adapter (hudson/FeedAdapter.java) - Ricardo
In software engineering, the adapter pattern is a software design pattern that allows the interface of an existing class to be used as another interface. It is often used to make existing classes work with others without modifying their source code.

Heres is an example of an Adapter Diagram.
![](https://upload.wikimedia.org/wikipedia/commons/4/4e/Adapter_pattern.png)


### Example of Interface on Hudson
```java
package hudson;

import java.util.Calendar;

/**
 * Provides a RSS feed view of the data.
 *
 * <p>
 * This interface allows data structure of any form to be exposed
 * as RSS feeds, just by writing a stateless singleton adapter code that
 * implements this interface.
 *
 * @author Kohsuke Kawaguchi
 */
public interface FeedAdapter<E> {
    /**
     * Gets the human readable title of the entry.
     * In RSS readers, this is usually displayed like an e-mail subject.
     */
    String getEntryTitle(E entry);

    /**
     * Gets the URL that represents this entry.
     * Relative to context root of the Hudson.
     */
    String getEntryUrl(E entry);

    /**
     * Unique ID of each entry.
     * RSS readers use this to determine what feeds are new and what are not.
     *
     * This needs to produce a tag URL as per RFC 4151, required by Atom 1.0.
     */
    String getEntryID(E entry);

    /**
     * (Potentially lengthy) plain text to be attached to the feed.
     * Can be null.
     */
    String getEntryDescription(E entry);

    /**
     * Timestamp of the last change in this entry.
     */
    Calendar getEntryTimestamp(E entry);

    /**
     * Author of this entry.
     */
    String getEntryAuthor(E entry);
}
```

###Decorator (hudson/URLConnectionDecorator.java) - Sara

####<u>Intents</u>
* The intent of this pattern is to add additional responsibilities dynamically to an object.

####<u>Class Diagram</u>

####<u>How to implement in Java</u>
```java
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

###Strategy (hudson e jenkins) - Ricardo


