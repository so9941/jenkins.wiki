# Design Patterns

In this page we will show which design patterns that we found in the Jenkin's project. For each pattern, we will explain it, show how we saw that on code and how to implement it in Java, that is the main programming language in Jenkins. <br/> <br/>
[Here](https://github.com/so9941/jenkins/tree/master/core/src/main/java), is where you can see all design patterns that this project contains. <br/> <br/>

##Creational
###Singleton (hudson - getInstance())
Singleton pattern exists in Jenkins project. <br/>

####**Intents**
The intents of this design pattern are:
* Ensure that only one instance of a class is created
* Provide a global point of access to the object. <br/>

####**Class Diagram**
![Singleton](https://s11.postimg.org/xhq9cz7j7/singleton.png)

###Factory (hudson e jenkins)

##Structural
###Adapter (hudson/FeedAdapter.java)
###Decorator (hudson/URLConnectionDecorator.java)
###Proxy (stapler e hudson/security)

##Behavioral
###Command (hudson/cli)
###Stategy (hudson e jenkins)