#Architectural Styles

##Repository
In a repository style there are two quite distinct kinds of components: a central data structure represents the current state, and a collection of independent components operate on the central data store. Interactions between the repository and its external components can vary significantly between systems.

### In the Project
This project interacts with repositories. If we see [that](https://wiki.jenkins-ci.org/display/JENKINS/Repository+Connector+Plugin), Jenkins has a Repository Connector Plugin that adds features for resolving artifacts from a Maven repository like Nexus or Artifactory.</br>
When installing this plugin, you'll be given an additional build parameter 'Maven Repository Artifact' and a build step 'Artifact Resolver', allowing you to select versions from a remote repository and to download the artifact.</br>
The Repository Connector Plugin can also be used to deploy artifacts to target servers and it uses Sonatype's Aether API internally to resolve artifacts from a repository and to determine the sorting order of versions.  </br> </br>

Also Jenkins uses the file system to store its data. Some data, like console output, are stored just as plain text file, some are stored as Java property files. But the majority of the structured data, such as how a project is configured, or various records of the build, are persisted by using XStream. </br>

This allows object state to be persisted relatively easily (including those from plugins), but one must pay attention to what's serialized in XML, and take measures to preserve backward compatibility. For example, in various parts of Jenkins you see the transient keyword (which instructs XStream not to bind the field to XML), fields left strictly for backward compatibility, or re-construction of in-memory data structure after data is loaded. </br>

As data is persisted, the repository style is included in Jenkins.


![Repository](https://avandeursen.files.wordpress.com/2013/12/jenkins-architecture.png?w=640)

##Pipes and Filters
In a pipe and filter style each component has a set of inputs and a set of outputs. A component reads streams of data on its inputs and produces streams of data on its outputs, delivering a complete instance of the result in a standard order. This is usually accomplished by applying a local transformation to the input streams and computing incrementally so output begins before input is consumed. Hence components are termed “filters”. The connectors of this style serve as conduits for the streams, transmitting outputs of one filter to inputs of another. Hence the connectors are termed “pipes”.

### In the Project
Jenkins supports the "pipes and filters" arquitecture style through the use of existing plugins. The same input passes by a pipeline of jobs (a chain of jobs). That process can be used with different quality assurance steps.
The importance of this style for Jenkins can be read [here](https://jenkins.io/doc/book/pipeline/).

Build Pipeline View Plugin: [[https://wiki.jenkins-ci.org/display/JENKINS/Build+Pipeline+Plugin]]

View Job Filters Plugin: [[https://wiki.jenkins-ci.org/display/JENKINS/View+Job+Filters]]

##Interpreter
In computer science, an interpreter is a computer program that directly executes, i.e. performs, instructions written in a programming or scripting language, without previously compiling them into a machine language program. An interpreter generally uses one of the following strategies for program execution:

* parse the source code and perform its behavior directly.
* translate source code into some efficient intermediate representation and immediately execute this.
* explicitly execute stored precompiled code made by a compiler which is part of the interpreter system.
Early versions of Lisp programming language and Dartmouth BASIC would be examples of the first type. Perl, Python, MATLAB, and Ruby are examples of the second, while UCSD Pascal is an example of the third type. Source programs are compiled ahead of time and stored as machine independent code, which is then linked at run-time and executed by an interpreter and/or compiler (for JIT systems). Some systems, such as Smalltalk and contemporary versions of BASIC and Java may also combine two and three. Interpreters of various types have also been constructed for many languages traditionally associated with compilation, such as Algol, Fortran, Cobol and C/C++

### In the Project
Jenkins has a few plugins that helps the developers to use other languages scripts inside Jenkins commando line. 

Heres an Example:

[An example of a script in "R"  being used in Jenkins](https://wiki.jenkins-ci.org/display/JENKINS/R+Plugin)

##Layered
Layered architecture focuses on the grouping of related functionality within an application into distinct layers that are stacked vertically on top of each other. Functionality within each layer is related by a common role or responsibility. Communication between layers is explicit and loosely coupled. Layering appropriately helps to support a strong separation of concerns that, in turn, supports flexibility and maintainability.

In a layered architecture, components are arranged in layers, ordered from lowest to highest, such that each layer only interacts with the one below it (providing its required interfaces) and the one above it (to which it provides required interfaces). The provided interface of the top layer is the provided interface of the system.

The two diagrams in next figure are equivalent. In both cases, Layer 2 provides the interface for the entire system. Layer 1 is inaccessible except to Layer 2, and Layer 0 is inaccessible except to Layer 1. Layer 0's required interfaces are provided by the underlying run-time environment.

[[https://github.com/Adalberto64/Apoio/blob/master/architecture-nested.png]]

### In the Project
An example of layered architecture in Jenkins can be found [here](https://wiki.jenkins-ci.org/display/JENKINS/Ruby+glue+layer).

##Event Systems - Implicit Invocation

The idea behind implicit invocation is that instead of invoking a procedure directly, a component can announce (or broadcast) one or more events. Other components in the system can register an interest in an event by associating a procedure with the event. When the event is announced the system itself invokes all of the procedures that have been registered for the event. Thus an event announcement ``implicitly'' causes the invocation of procedures in other modules. </br>
The components in an implicit invocation style are modules whose interfaces provide both a collection of procedures (as with abstract data types) and a set of events. 


### In the Project

Jenkins supports the "master/slave" mode, where the workload of building projects are delegated to multiple "slave" nodes, allowing a single Jenkins installation to host a large number of projects, or to provide different environments needed for builds/tests. This document describes this mode and how to use it.

As it is possible to see in the image bellow, the _Master_ has some _Slaves_ to execute some tasks.

![Event System](http://image.slidesharecdn.com/jenkinsforjavaworld-140723031508-phpapp02/95/jenkins-for-java-world-8-638.jpg?cb=1406085432)

And if we compare this image with the image bellow, we can see that the Implicit Invocation is similar to this master/slave mode that exists in Jenkins.  

![Implicit Invocation](https://s14.postimg.org/65qk2vysx/Captura_de_Ecr_172.png)