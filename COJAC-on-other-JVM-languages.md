# COJAC applied on other JVM languages 

As COJAC instruments JVM bytecode, it's interesting to investigate to what extent it 
does the job when dealing with other source languages that target the JVM. Here is a 
summary of what we extrapolated via experiments on 6 alternative languages ported on 
the JVM (we studied that in ~2020, things probably have evolved in-between). 

- **Kotlin**: apparently both the "numerical sniffer" (and other "numerical 
behaviors") and the "enriching wrapper" can successfully be used. As a piece of
advice, class instrumentation should be excluded in Kotlin's internal stuff, i.e. 
it's relevant to add the COJAC option `-Xb kotlin.jvm`.

- **Scala**: the numerical sniffer seems fully functional. The wrapping mechanism 
can also be used with this language. However, there a small hack around the 
"magic methods" feature : such methods must be imported from a Java class, simply 
because it is not possible to define "static methods" in Scala. [Well, it
would be possible to change our COJAC implementation so that we also accept non-static
magic methods, but it has not been done yet.]

- **Jython**: the numerical sniffer can be used, although it must be kept in mind
that the Python3 language itself has numerical conventions different from Java, with e.g. 
no integer overflows (automatic promotion to bigint), and explicit error throwing 
on some float calculations (like 3./.0 or pow(9.,500.0)). Another complication is
that COJAC locates the numerical anomalies in the internal Jython classes (so the
original location is lost). The wrapping mechanism is only partially functional
(e.g. it fails on an array of floats), and magic methods are not supported.

- **JRuby**: during the bytecode analysis, it appeared that JRuby uses an interpreter 
that generates low-level code. The bytecode no longer contains the operations 
that COJAC instruments, making JRuby a bad candidate for using the tool.

- **Clojure**: that language seems to hava a numerical model somewhat different from Java. 
And here too, the anomalies are indicated in the internal classes of Closure infrastructure.
The wrapper mechanism cannot be used.

- **Groovy**: all tests could be validated. In order for COJAC to detect anomalies, values must first be defined in a variable and then these variables must be used in the various operations.
the instrumentation of a class using wrappers detects errors from the class itself, which interrupts the instrumentation. Therefore, the mechanism can't be applied to Groovy code.


In general, there are several ways to "bring" a source language on the JVM. The 
compiling process might:

- offer a direct match for the source-level constructs, so that each
"method" becomes indeed a JVM method in a straight correspondence (same name, 
parameters and return values). 

- apply a somewhat looser correspondence, e.g. with identifier mangling, additional 
parameters, maybe `a.f(b)` becoming `G.f(a,b)` etc.

- break the method mapping, e.g. `a.f(b)` becoming `a.apply("f", b)`

- rely on an ad-hoc low-level language, with its own dedicated interpreter running 
inside the JVM

Those approaches bring growing levels of annoyance for COJAC. Typically when the sniffer signals
something, it won't be able to form a reasonable message and point to the corresponding
location in the user source code. 
