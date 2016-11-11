#Architecture Patterns

Jenkins uses **Inversion of Control** architectural pattern. Inversion of Control (IoC) is an abstract principle in software design in which:
* The flow of control of a system is inverted compared to procedural programming;
* The main control of the program is inverted, moved from you to the framework.

Inversion of control typically rely on callbacks [1]. IoC is a generic term meaning rather than having the application call the methods in a framework, the framework calls implementations provided by the application.

In Jenkins, IoC is implemented using **Dependency Injection** [2], where implementations are passed into an object through constructors/setters/service look-ups, which the object will 'depend' on in order to behave correctly.The basic idea of the Dependency Injection is to have a separate object, an assembler, that populates a field in the lister class with an appropriate implementation for the finder interface [3].

Jenkins is written in Java, and it uses Google Guice [4] as a lightweight dependency injection. Guice alleviates the need for factories and the use of new in Java code. Guice's @Inject annotation replaces the "new" instruction.

## Jenkins Dependency Injection
Jenkins contains an abstract class ExtensionFinder.java, which other classes can extend in order to allow Jenkins to discover dependency injection containers. The class can be found [here](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/ExtensionFinder.java).
The modules are discovered and then injected in the active Jenkins instance.
```java
List < Module > modules = new ArrayList < > ();
modules.add(new AbstractModule() {
    @Override
    protected void configure() {
        Jenkins j = Jenkins.getInstance();
        bind(Jenkins.class).toInstance(j);
        bind(PluginManager.class).toInstance(j.getPluginManager());
    }
});
modules.add(new SezpozModule(sezpozIndex));

for (ExtensionComponent < Module > ec: moduleFinder.find(Module.class, Hudson.getInstance())) {
    modules.add(ec.getInstance());
}

try {
    container = Guice.createInjector(modules);
} catch (Throwable e) {
    LOGGER.log(Level.SEVERE, "Failed to create Guice container from all the plugins", e);
    // failing to load all bindings are disastrous, so recover by creating minimum that works
    // by just including the core
    container = Guice.createInjector(new SezpozModule(loadSezpozIndices(Jenkins.class.getClassLoader())));
}
```

## Jenkins Dependency Injection Configuration
Google Guice dependency injection configuration in Jenkins.java class (Root object of the system) can be found [here](https://github.com/so9941/jenkins/blob/3e2e01717976a1f1221874bfd576429c5c48b8a6/core/src/main/java/jenkins/model/Jenkins.java).
```java
// set up Guice to enable injection as early as possible
// before this milestone, ExtensionList.ensureLoaded() won't actually try to locate instances
ExtensionList.lookup(ExtensionFinder.class).getComponents();
```

## Testing Dependency Injection
ExtensionFinderTest.java class to test dependency injection can be found [here](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/test/src/test/java/hudson/ExtensionFinderTest.java).
```java
/**
 * Extensions are Guice components, so it should support injection.
*/
public void testInjection() {
    InjectingExtension i = PageDecorator.all().get(InjectingExtension.class);
    assertNotNull(i.foo);
    assertEquals("lion king",i.value);
}
```

[1] [Architectural Patterns, Svetlin Nakov, Telerik Corporation](http://www.slideshare.net/nakov/architectural-patterns-and-software-architectures-clientserver-multitier-mvc-mvp-mvvm-ioc-di-soa-cloud-computing?ref=https://www.linkedin.com/)

[2] [Dependency Injection, Jenkins ](https://wiki.jenkins-ci.org/display/JENKINS/Dependency+Injection)

[3] [Inversion of Control Containers and the Dependency Injection pattern, Martin Fowler](http://martinfowler.com/articles/injection.html#InversionOfControl)

[4] [Google Guice](https://github.com/google/guice)
