# 4+1 Architecture

4+1 is a view model designed by Philippe Kruchten for "describing the architecture of software-intensive systems, based on the use of multiple, concurrent views": _Development_ view, _Logical_ view, _Physical_ view and _Process_ view, as you can see bellow.

![4+1](https://s13.postimg.org/k75rmhu93/Captura_de_Ecr_244.png)

The views are used to describe the system from the viewpoint of different stakeholders, such as end-users, developers and project managers. Using several concurrent views or perspectives, with different notations each one is addressed to one specific set for concerns. In addition, Use Cases or _Scenarios_ were selected to illustrate the architecture serving as the 'plus one' view.

***

## Development View 
* A package diagram in the Unified Modeling Language depicts the dependencies between the packages that make up a model.
* In addition to the standard UML Dependency relationship, there are two special types of dependencies defined between packages:
package import
package merge
* A package import is "a relationship between an importing namespace and a package, indicating that the importing namespace adds the names of the members of the package to its own namespace." By default, an unlabeled dependency between two packages is interpreted as a package import relationship. In this relationship, elements within the target package will be imported into the source package.
* A package merge is "a directed relationship between two packages, that indicates that the contents of the two packages are to be combined. It is very similar to Generalization in the sense that the source element conceptually adds the characteristics of the target element to its own characteristics resulting in an element that combines the characteristics of both" In this relationship, if an element exists within both the source package and the target package, then the source element's definition will be expanded to include the target element's definition.

###UML diagrams used to represent this view
* Package diagrams

### Viewer
* Programmers and Software Managers

###In the Project
_Package Diagram_

![PackageDiagram](https://s15.postimg.org/tr3rbevcb/Package.png?2)

This a representation of a Package Diagram present in Jenkins/Hudson.
The Packages are imported inside the program.

You can see ([here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/FileSystemProvisionerDescriptor.java)) a package import in Jenkins/Hudson

```java
package hudson;

import hudson.model.Descriptor;
import hudson.model.TaskListener;
```


You can see ([here](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/model/Action.java)) a class that is imported in Jenkins/Hudson
```java
package hudson.model;
import hudson.Functions;
import javax.annotation.CheckForNull;

public interface Action extends ModelObject {
}
```

## Logical View 
The logical view is concerned with the functionality that the system provides to end-users. 

###UML diagrams used to represent this view
* Activity diagrams
* Class diagrams
* State diagrams

### Viewer
* End-user

###In the Project

_Activity Diagram_ <br>
Jenkins has already available ([here](https://wiki.jenkins-ci.org/display/JENKINS/TestLink+Plugin+behaviour+in+distributed+environments)) an activity diagram that was made to help the user to understand how the plug-in behaves in distributed environements. 

![plugInBehaviour](https://wiki.jenkins-ci.org/download/attachments/55935094/ActivityDiagram1.jpg?version=1&modificationDate=1300201831000)

_Class Diagram_<br>
To show an example of a _Class Diagram_ that is included in this type of view, we can begin to see [CoreEnvironmentContributor](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/model/CoreEnvironmentContributor.java) class, located at _jenkins/model_. This class extends an abstract class, called [EnvironmentContributor](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/EnvironmentContributor.java) - _hudson/model_. And that class implements an interface already referred in [Design Patterns](https://github.com/so9941/jenkins/wiki/Design-Patterns) file - [ExtensionPoint](https://github.com/so9941/jenkins/blob/master/core/src/main/java/hudson/ExtensionPoint.java) interface. After that, if we analyze, there are many abstract classes that implements that interface too - [WokspaceListener](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/WorkspaceListener.java), [BuildStepListener](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/BuildStepListener.java), [ComputerPanelBox](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/ComputerPanelBox.java), [TransientViewActionFactory](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/hudson/model/TransientViewActionFactory.java), [InstallStateFilter](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/install/InstallStateFilter.java), [SlaveSystemInfo](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/slaves/systemInfo/SlaveSystemInfo.java), [PingFailureAnalyzer](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/slaves/PingFailureAnalyzer.java), [WorkspaceLocator](https://github.com/so9941/jenkins/blob/08def67a18eee51de9f3f99bc2a792fee1c160e0/core/src/main/java/jenkins/slaves/WorkspaceLocator.java) are some examples.

![ClassDiagram](https://s14.postimg.org/gdzdl4ktt/class_Diagram_Logic.png)

_State Diagram_ <br>
To represent how Jenkins works, it is possible represent the flow with a state diagram. Initially the developer pushes new code into a source repository and then, Jenkins run tests and see if all are working properly. It rejects the build if they fail (optional) and can deploy to other servers if they do not fail (optional too).

![StateDiagram](https://s24.postimg.org/7hpi1721h/state_Diagram_Logic2.png)

## Physical View 
The physical view depicts the system from a system engineer's point of view. It is concerned with the topology of software components on the physical layer as well as the physical connections between these components.

###UML diagrams used to represent this view
* Deployment diagrams

### Viewer
* System engineer

###In the Project
Jenkins require Java (7 or higher) to run. That means that it can be installed in Unix/Linux or Windows environments.

Jenkins can run stand-alone in it’s own process using it’s own _web server_. It can also run as one _servlet_ in an existing framework, such as Tomcat.
When running as a web server, Jenkins listens on port 8080. When running within a servlet, a _".war"_ file is generated to be placed inside the container. 

Jenkins does not uses relational or non-relational databases. Jenkins uses the file system to store its data. Some data, like console output, are stored just as _plain text file_, some are stored as _Java property files_. But the majority of the structured data, such as how a project is configured, or various records of the build, are persisted by using _XStream_ (XML serialization).

Minimum Recommended Configuration:
* Java 7
* 256MB free memory
* 1GB+ free disk space

Recommended Configuration for Small Team:
* Java 8
* 1GB+ free memory
* 50GB+ free disk space

[![Deployment Diagram.png](https://s17.postimg.org/gcnetg4rj/Deployment_Diagram.png)](https://postimg.org/image/ct1h3n21n/)

## Process View

The process view deals with the dynamic aspects of the system, explains the system processes and how they communicate, and focuses on the runtime behavior of the system. The process view addresses concurrency, distribution, integrators, performance, and scalability, etc.

###UML diagrams used to represent this view
* Activity diagram

### Viewer
* Integrators

###In the Project

In this project is possible to see an activity diagram that represents the Jenkins job for deployment. 
The first step is to trigger Jenkins job for deployment, followed by executing shell script. After that, it is sent a notification before deployment. If build failed, it is sent other notification (fail notification). In the other case, if build is in progress, it is sent too a fail notification, but if it is not in progress, build is disabled and it is started the deployment, build is enabled, it is made an application health summary, and at the end, it is sent a build success notification.

[[https://github.com/Adalberto64/Apoio/blob/master/Jenkins%20-%20Activity%20Diagram.png]]

## Scenarios 
This fifth view describe the architecture which is illustrated using a small set of use cases, or scenarios. The scenarios describe sequences of interactions between objects and between processes. They are used to identify architectural elements and to illustrate and validate the architecture design. They also serve as a starting point for tests of an architecture prototype. This view is also known as the use case view.

###UML diagrams used to represent this view
* Use Cases diagram describing sequences of interactions between objects and between processes.

### Viewer
* All users of other views and Evaluators.

###In the Project
In Jenkins there are two actors: developer and Jenkins master server. For each actor there are some use cases associated. To describe that, it will be presented a scenario to show the process of how the developer and the Jenkins master server will interact with the system.

Carlos is a developer that uses Jenkins. Now it is the time to commit his changes to source code (1). He made that and we wants to see all commit history (2), as well as view detailed console output (3). Another thing that Carlos wants to see is if there are some errors (4), which is very important to know if there is something to correct, and also view testing pipeline (5), with the same goal.

And to understand what Jenkins master server does, it will be presented all the tasks associated to this. 
Jenkins master server first of all checks if there are new commits (6). If something is new, it will schedule build jobs (7). It also manages builds in the pipeline (8) and executes build jobs directly (9).
The build results are presented by Jenkins master server (11), after the record (10). But if the build was faulty, it will not be dispatched.
For this tasks, Jenkins master server dispatches builds to slaves (12), monitors that slaves (13) and checks their states (14).

![Use Cases](https://s29.postimg.org/tcs1dflzb/uc_Jenkins.png)



***

[1] [4+1 architectural view model](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model) </br>

[2] [4+1 View Model of Software Architecture](https://www.google.pt/url?sa=t&rct=j&q=&esrc=s&source=web&cd=10&cad=rja&uact=8&ved=0ahUKEwiru-ntks7QAhWIchQKHWOWDA4QFghOMAk&url=http%3A%2F%2Fplg.uwaterloo.ca%2F~holt%2Fcs%2F446%2F08%2Fslides%2Fmazeiar-kruchten-4%2B1.ppt&usg=AFQjCNFnNE2nOzD3CPtETTzDf-YnCUDcfA&sig2=ViS7bAKSnhNhdJ4Teo2w4A)