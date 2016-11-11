#Architectural Styles

##Repository

### In the Project
![Repository](https://avandeursen.files.wordpress.com/2013/12/jenkins-architecture.png?w=640)

##Pipes and Filters

### In the Project

##Interpreter

### In the Project

##Layered

### In the Project

##Event Systems - Implicit Invocation


### In the Project
Jenkins supports the "master/slave" mode, where the workload of building projects are delegated to multiple "slave" nodes, allowing a single Jenkins installation to host a large number of projects, or to provide different environments needed for builds/tests. This document describes this mode and how to use it.

As it is possible to see in the image bellow, the _Master_ has some _Slaves_ to execute some tasks.

![Event System](http://image.slidesharecdn.com/jenkinsforjavaworld-140723031508-phpapp02/95/jenkins-for-java-world-8-638.jpg?cb=1406085432)

And if we compare this image with the image bellow, we can see that the Implicit Invocation is similar to this master/slave mode that exists in Jenkins.  

![Implicit Invocation](https://s21.postimg.org/w3m6b0jdj/Captura_de_Ecr_172.png)


***


###O que é para fazer em cada estilo:
* O que é/para que serve
* Porque é que achamos adequado o estilo, tendo em conta o projecto

### Estilos que falamos:
* Repository - integra com repositórios </br>
* Pipes and Filters
* Interpreter - tem algumas classes que referem interpretadores
* Layered
* Comunicação Explicita/Implicita - Por causa do slave/master (havia uma imagem que dava para perceber isto)
