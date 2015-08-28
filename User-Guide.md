# Jumi Actors User Guide

Jumi Actors is somewhat different from other actor libraries:

The main difference is that with Jumi Actors the thread where each actor runs is determined explicitly when the actor is created. This makes it possible for an actor to for example create callbacks as one-off actors (usually inner classes or another interface of the same class) to receive responses from other actors and share some mutable state between those callbacks and the surrounding actor.

Another difference is that individual actors do not need to be stopped explicitly, but they will be garbage collected by the JVM after nobody holds an [ActorRef](http://jumi.fi/api/jumi-actors/fi/jumi/actors/ActorRef.html) to them. Instead, the [ActorThreads](http://jumi.fi/api/jumi-actors/fi/jumi/actors/ActorThread.html) must be explicitly stopped and that will stop *all* actors which were bound to the same thread.


## Getting Started

To get started with Jumi Actors, add to your project [a dependency to *jumi-actors*][maven-central] and read through [the examples](https://github.com/orfjackal/jumi-actors/tree/master/jumi-actors/src/test/java/fi/jumi/actors/examples):

- The comments in [HelloWorld](https://github.com/orfjackal/jumi-actors/blob/master/jumi-actors/src/test/java/fi/jumi/actors/examples/HelloWorld.java) explain the basic concepts.

- [Pi](https://github.com/orfjackal/jumi-actors/blob/master/jumi-actors/src/test/java/fi/jumi/actors/examples/Pi.java) gives an example of a couple of communicating actors and the use of worker threads. This is based on the example in [Akka's Getting Started Tutorial](http://doc.akka.io/docs/akka/2.0.2/intro/getting-started-first-java.html) so that you can compare these two actor libraries.

- [PiTest](https://github.com/orfjackal/jumi-actors/blob/master/jumi-actors/src/test/java/fi/jumi/actors/examples/PiTest.java) shows how code using Jumi Actors can be unit tested without the container, and how integration/collaboration tests can be written easier using [SingleThreadedActors](http://jumi.fi/api/jumi-actors/fi/jumi/actors/SingleThreadedActors.html).

You may also [browse the Javadocs](http://jumi.fi/api/jumi-actors/).


## Using Code Generator Instead of Reflection

Most people might prefer using the reflection based [DynamicEventizerProvider](http://jumi.fi/api/jumi-actors/fi/jumi/actors/eventizers/dynamic/DynamicEventizerProvider.html) which supports all actor interfaces. But it's also possible to use the [*jumi-actors-generator*][maven-central] to generate the eventizers at compile time and thus avoid reflection.

Add *jumi-actors-generator* as a dependency (in Maven's *provided* scope), add the [@GenerateEventizer](https://github.com/orfjackal/jumi-actors/blob/master/jumi-actors-generator/src/main/java/fi/jumi/actors/generator/GenerateEventizer.java) annotation on the event interface, and the Java compiler will automatically generate the eventizers when the interface is compiled. The generated eventizers can be passed to the actors container by using [ComposedEventizerProvider](http://jumi.fi/api/jumi-actors/fi/jumi/actors/eventizers/ComposedEventizerProvider.html).

### Maven Plugin (Deprecated)

It's also possible to use the [*jumi-actors-maven-plugin*][maven-central] to generate the eventizers at compile time and thus avoid reflection. The generated eventizers can be passed to the actors container by using [ComposedEventizerProvider](http://jumi.fi/api/jumi-actors/fi/jumi/actors/eventizers/ComposedEventizerProvider.html).

To learn how to use that Maven plugin, see [jumi-core/pom.xml](https://github.com/orfjackal/jumi/blob/52ad07784aca4b0b357fc1255ba9e7f691c608fb/jumi-core/pom.xml#L87) and [jumi-daemon's Main](https://github.com/orfjackal/jumi/blob/52ad07784aca4b0b357fc1255ba9e7f691c608fb/jumi-daemon/src/main/java/fi/jumi/daemon/Main.java#L69).


## Checking Thread-Safety

Jumi has a [Java Agent](http://docs.oracle.com/javase/6/docs/api/java/lang/instrument/package-summary.html) which can be used to check at runtime that the instances of all classes annotated with [@NotThreadSafe](http://code.google.com/p/jsr-305/source/browse/trunk/ri/src/main/java/javax/annotation/concurrent/NotThreadSafe.java) are only accessed from one thread. If such an object is called from two different threads (during its lifetime), an exception will be thrown. This is a stronger guarantee than not being accessed from two threads concurrently, but works well with Jumi Actors' threading model.

The [*thread-safety-agent*][maven-central] can be used with the `-javaagent` JVM option. For an example see Jumi's [end-to-end-tests/pom.xml](https://github.com/orfjackal/jumi/blob/master/end-to-end-tests/pom.xml).


[maven-central]: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22fi.jumi.actors%22
