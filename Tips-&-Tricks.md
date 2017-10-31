This page should serve as a knowledge base for different components used in our project (e.g, JSF, EJB).


JSF tips:
http://www.manorrock.com/blog/jsf_tips.html


CDI Weld:

Weld is CDI (Context dependency injection framework) introduced in Java EE 6, the Idea is that you have a 'CDI managed bean' a simple, normal Java class (also called POJO, plain old java object) that you annotated with different annotations (@Dependent for example: tells you that the class's life cycle, tells you how much it lives before it's garbage collected by JVM, will tell Weld that this is a CDI bean  ) then Weld can 'inject', that is instantiate this managed classes where it will find a @Inject annotation. Weld runs of the sever (GlassFish, Wildfly)

Example:

@ApplicationScoped
public class A{

@AnnotationToMarkAsBean
A(){

}

} 


class B{

@Inject
A a // will not be instantiated by CDI 

}

------------ End of example



---------- HOW to resolve CDI ambiguous dependency

If you have a interface

interface Interf{ }

and two CDI beans that implement the interface:
@Dependent
class A implements Interf {}

@Dependent
class B implements Interf {}

there will be problems when you try to inject:

class Client{
@Inject
Intef f
}

So you can annotate the classes with @Named("Name") and tell the injection point which one to use:

@Dependent
@Named("ClassA")
class A implements Interf {}

@Dependent
@Named("ClassB")
class B implements Interf {}


class Client{
@Inject @Named("ClassA")
Intef f
}

---------end of example