#Architecture Patterns

Jenkins uses **Inversion of Control** architectural pattern. Inversion of Control (IoC) is an abstract principle in software design in which:
* The flow of control of a system is inverted compared to procedural programming;
* The main control of the program is inverted, moved from you to the framework.

Inversion of control typically rely on callbacks [1]. IoC is a generic term meaning rather than having the application call the methods in a framework, the framework calls implementations provided by the application.

In Jenkins, IoC is implemented using **Dependency Injection** [2], where implementations are passed into an object through constructors/setters/service look-ups, which the object will 'depend' on in order to behave correctly.The basic idea of the Dependency Injection is to have a separate object, an assembler, that populates a field in the lister class with an appropriate implementation for the finder interface [3].

Jenkins is written in Java, and it uses Google Guice [4] as a lightweight dependency injection. Guice alleviates the need for factories and the use of new in Java code. Guice's @Inject annotation replaces the "new" instruction.


[1] [Architectural Patterns, Svetlin Nakov, Telerik Corporation](http://www.slideshare.net/nakov/architectural-patterns-and-software-architectures-clientserver-multitier-mvc-mvp-mvvm-ioc-di-soa-cloud-computing?ref=https://www.linkedin.com/)

[2] [Dependency Injection, Jenkins ](https://wiki.jenkins-ci.org/display/JENKINS/Dependency+Injection)

[3] [Inversion of Control Containers and the Dependency Injection pattern, Martin Fowler](http://martinfowler.com/articles/injection.html#InversionOfControl)

[4] [Google Guice](https://github.com/google/guice)
