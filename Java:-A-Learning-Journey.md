> Use the roadmaps site to understand flow of learning: https://roadmap.sh/java 

## What is Java?
Java is a widely-used programming language for coding web applications. It has been a popular choice among developers for over two decades, with millions of Java applications in use today. Java is a multi-platform, object-oriented, and network-centric language that can be used as a platform in itself. It is a fast, secure, reliable programming language for coding everything from mobile apps and enterprise software to big data applications and server-side technologies [[1](#References)]

## Explain it's architecture
Java has two processes, compilation, and interpretation. The Java Compiler converts the code present in Java into byte codes. The Java Virtual Machine (JVM) converts the byte codes into machine code which the machine executes directly.[[2](#References)]

> We can describe this process in the following steps:

> 1. The source code goes to the Java Compiler
> 1. The Java Compiler converts it into byte codes
> 1. The byte codes go to the Java Virtual Machine 
> 1. Finally, it goes to the OS (operating system)

The different components of Java are:

### JVM (Java Virtual Machine)
The creators of Java wanted it to be WORA (Write Once Run Anywhere). This means you can run its applications on any platform, but the thing that gives Java this quality is JVM. The JVM provides the environment to execute Java code. It interprets the bytecode and converts that into machine code so the machine could run the Java program. 

JVM loads verify and execute the code. It also provides the runtime environment to the code so it could run in the machine. 

### JRE (Java Runtime Environment)
The JRE builds a runtime environment where you can execute the Java programs. It takes the Java code and combines the same with the required libraries. The JRE also initiates the JVM for its execution. The Java Runtime Environment has the required software and libraries so you can run the programs.

### JDK (Java Development Kit)
You’d use the JDK to develop Java apps and programs. It is a [software development](https://www.upgrad.com/blog/software-development-project-ideas-topics-for-beginners/) environment and contains multiple development tools including the JRE, a compiler, an interpreter, a documentation generator, and an archiver with others.

## Sites for quick refreshers
1. https://www.w3schools.com/java/default.asp

##### References
1. https://aws.amazon.com/what-is/java/
2. https://www.upgrad.com/blog/java-architecture-components-explained/