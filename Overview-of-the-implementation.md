   # Overview of a possible implementation

This is an attempt to render how the Metrics Framework could be implemented and used, starting from the user's point of view, then exploring the call stack top-down to observe the key parts of the framework in action. The code samples shown here should not be considered definitive, as they only illustrate one possible (and incomplete) implementation. I'd gladly take any feedback.

The snippets shown are taken from the `metrics-prework` branch of [my fork](https://github.com/Oowekyala/pmd).

## Sample use in a rule

This is a sample code showing how the framework might be used in a simple rule.

```java
// ...
import net.sourceforge.pmd.lang.java.metrics.Metrics;
import net.sourceforge.pmd.lang.java.metrics.Metrics.ClassMetricKey;

public class AtfdRule extends AbstractJavaRule {
    public Object visit(ASTClassOrInterfaceDeclaration node, Object data) {
        double atfd = Metrics.get(ClassMetricKey.ATFD, node);
        if (atfd > .3) {
            addViolation(data, node);
        }
        return data;
    }
}

```

As we can see, the outer interface of the framework can be made really straightforward, with a simple call to a static method defined in the façade class (`Metrics`).

## Outer layer of the framework

Let's take a look at how that works inside the `Metrics` class.

```java
/** This is the façade of the framework */
public class Metrics {

    /* Holds sufficient statistics gathered by the visitor */
    private static PackageStats m_holder;

    /* References all available class metrics */
    public static enum ClassMetricKey {
        ATFD(new AtfdMetric()),
        // ...
        WMC(new WmcMetric());
        
        /* The object used to calculate the metric */
        private final ClassMetric calculator;
        
        ClassMetricKey(ClassMetric m) {
            calculator = m;
        }

        ClassMetric getCalculator() {
            return calculator;
        }
    }
    
    /* References all available operation metrics */
    public static enum OperationMetricKey {
        ATFD(new AtfdMetric()),
        // ...
        ;
        
        /* The object used to calculate the metric */
        private final OperationMetric calculator;
        
        OperationMetricKey(OperationMetric m) {
            calculator = m;
        }

        OperationMetric getCalculator() {
            return calculator;
        }
    }

    /** Computes a metric identified by its code on a class AST node */
    public static double get(ClassMetricKey key, ASTClassOrInterfaceDeclaration node) {
        return key.getCalculator().computeFor(node, m_holder);
    }

    /** Computes a metric identified by its code on a method AST node */
    public static double get(OperationMetricKey key, ASTMethodOrConstructorDeclaration node) {
        return key.getCalculator().computeFor(node, m_holder);
    }
}
```

The rule asks for a metric to be computed using a key to identify the metric and an AST node. For now, the only metrics considered are those computed on classes and those computed on methods. Different keys exist for each metric capability, even if it's for the same metric, so that Java's static typing can ensure the metric selected can be applied to the given node. The type of the node passed as parameter then selects a method (`Metrics.get`) among overloads. The computation is delegated to the `Metric` object.

`Metric` objects compute metrics using a `PackageStats` object (data structure described below) and a node. We provide the following interface hierachy:

```java
public interface Metric {
    // Marker interface
}

public interface ClassMetric extends Metric {
    double computeFor(ASTClassOrInterfaceDeclaration node, PackageStats holder);
}


public interface OperationMetric extends Metric {
    double computeFor(ASTMethodOrConstructorDeclaration node, PackageStats holder);
}

```
Using this hierarchy, Java's static typing and method overloading, we ensure the selection of the correct method and cleanly separate method metrics from class metrics. Notice that `ASTMethodDeclaration` and `ASTConstructorDeclaration` are grouped under an umbrella marker interface, because operation metrics make no difference between a constructor or a method to compute their value.

Metrics can be added to the framework by implementing those interfaces, eg:
```java
public class AtfdMetric extends AbstractMetric implements ClassMetric, OperationMetric {
    // ...
}
public class WmcMetric extends AbstractMetric implements ClassMetric {
    // ...
}
```
The metric is made available to the user after adding a key to the enums corresponding to the metric's capabilities.

What's already been described is a general overview of the outer layer of the framework. The proposed architecture has the advantages of being:
* **Simple**, to minimize maintainment costs and ease the use of metrics in rules;
* **Extensible**, as adding new metrics outer interface demands very little effort (once it's implemented);
* **Safe**, as the metric's capabilities are checked at compilation time via the static type of the key's enum.

## Implementation of a metric

As already stated, `Metric` objects only encapsulate the computational logic of a metric. That is a tricky part of the implementation, and the one that varies the wildliest from metric to metric. All metrics are supported by a base abstract class which gathers some logic common to most metrics. Here is an example of what `AbstractMetric` could contain:

```java
public abstract class AbstractMetric {
    /* Filter for the capabilities of the metric */
    protected OperationSigMask operationMask;

    protected List<String> findAllCalls(ASTMethodDeclaration node) {
        List<String> result = new ArrayList<>();
        // Find the qualified names of all methods called in that method's block
        return result;
        // Requires Type Resolution to support method invocations
        // Most metrics do not need that
    }
    
    /* Checks capabilities of a metric. May be superfluous */
    protected boolean checkMaskIsMatching(ASTMethodDeclaration node) {
        OperationSignature sig = OperationSignature.buildFor(node);
        return operationMask.covers(sig);
    }
}
```
The method `findAllCalls` may prove very handy to resolve *USING* relationships in the system: it returns the qualified names of all methods called in the method. These names can in turn be used to query the data structure, as we'll see below. This method, however, depends on Type Resolution's ability to resolve method invocation and field access.

#### Things to consider
* Other utility methods could be provided, for instance to get all field accesses.


### Operation and field signatures

The `OperationSigMask` in `AbstractMetric` is used to find whether the metric can be computed on a method or not. In the framework, we use *operation signatures* to check for finer metrics capabilities. An operation (method, constructor), has a signature of the following form:

--- |Visibility | Role | isAbstract
--- |-----------|------|--------------
**Possible values**|{public, package private, protected, private} | {constructor, getter or setter, static operation, method} | {true, false}

The set of possible values are rendered using `enum`s.

Operations can be filtered using an `OperationSigMask`, which stores the visibilities and roles it considers. These can be used to ignore e.g. abstract methods for metrics that cannot be computed on such methods (e.g. ATFD). For instance, `AtfdMetric` checks for abstract methods and ignores them in the following way:


```java
public class AtfdMetric extends AbstractMetric implements ClassMetric, MethodMetric {
    
    public AtfdMetric() {
        operationMask = new OperationSigMask();
        operationMask.setAllVisibility();
        operationMask.setAllRoles();
        operationMask.remove(Role.CONSTRUCTOR);
        // constructors are not interesting
        // abstract is disabled by default
    }
    
    @Override
    public double computeFor(ASTMethodDeclaration node, PackageStats holder) {
        if (!checkMaskIsMatching(node)) {
            return Double.NaN;
        }
        // ...
    }
}
``` 
**Note:** This fine capability checking could be superfluous, as most metrics only need to check abstract and concrete nodes.

But signatures and signature masks are much more powerful, and can directly be used to compute metrics. For example, ATFD counts the number of attributes from unrelated classes that are accesses directly or through a getter/ setter. We can use a signature filter to count the number of getters or setters accessed. Consider the following code:

```java
public double computeFor(ASTMethodDeclaration node, PackageStats holder) {
    //...
    OperationSigMask targetOps = new OperationSigMask();
    targetOps.setVisibilityMask(Visibility.PUBLIC);
    targetOps.setRoleMask(Role.GETTER_OR_SETTER);
     
    List<String> callQNames = findAllCalls(node);
    int foreignCalls = 0;
    for (String name : callQNames) {
        if (holder.hasMatchingSig(name, targetOps)) {
            foreignCalls++;
        }
    }
//....
}
```

Here we create a signature filter that matches only public getters/ setters, then query the statistics gathered on the project (`holder`) for the signature of each operation called from the measured operation. If that signature is covered by the filter, we increment a counter. 

**Note:** The above example is not sufficient to compute ATFD, but could be part of the work.

Many metrics could also directly use the AST node they must be computed on, and AST exploration. Signature matching is just a convenient tool to prevent a full exploration of a class node while looking for eg accessors. A simple example would be the LOC (Lines of Code) metric, whose `computeFor` method may look like the following:

```java
public double computeFor(ASTMethodDeclaration node, PackageStats holder) {
    //...
    return node.getEndLine() - node.getBeginLine();
}
```

### PackageStats data structure

That brings us to the previously undescribed data structure of type `PackageStats`, and how it can be used in the rules. The data structure is actually a tree representing the package structure of the system. Basically a package stats object store stats about each class it contains (`ClassStats`), and references to its subpackages stats.

`ClassStats` in turn store a header and a map that maps `OperationSignature` keys to a method stats list. That choice is explained by the fact that many methods have the same signature, and because indexing on the signature could be faster when trying to match an `OperationSigMask` with existing methods. `ClassStats` also store references to their superclasses and subclasses, so as to navigate a class' hierarchy in order to find overrides. This will be useful to compute NAS, PNAS, BOvR, and CDISP, as they need to resolve method overrides.

`MethodStats` store the name of the method, and also will have to contain the name of the method that the method overrides. This will be used to compute metrics that need to resolve overrides and eg find the number of classes in which an operation is defined. To find the overridden method's name, we will need either to store the arguments of a method, or a reference to the ast node of the method to find the arguments when needed. This extra information will only be used temporarily in the step that resolve overrides (see [below](#ast-visitor)).

When looking for *USING* relationships, we can query the `PackageStats` for the signature of a qualified name to see if it conforms to a signature mask. When doing so, the package stats are recursively explored to find a class for the qualified name, then, for each operation signature that's referenced in the `ClassStats` object, if it is covered by the mask, we try to find the method's name in the method list that it's mapped to.

The `PackageStats` that's passed to the metrics for their computations is the top level (nameless) package.

#### Things to consider
These are things I've yet to think about thoroughly
* The DS could be used to memoize previously computed metrics, but the memoization infrastructure could also be externalised. I think using the DS may help provide quick lookup thanks to its navigable tree structure.

### Specific implementation strategies
I've created an index of all metrics in [this page](https://github.com/Oowekyala/PMD-Metrics-framework-wiki/wiki/Index-of-all-metrics-with-implementation-notes) which describes a possible implementation strategy for each metric, using the tools that I just presented.

## AST visitor

### Project exploration
Before rules are applied, a visitor roams the AST of all files to fill the data structure. The role of the visitor appears quite straightforward: mirroring the package structure of the project and referencing the signatures of every method and field encountered. This exploration will need the `auxclasspath` to be complete, to resolve method calls.

Some inheritance-related metrics require to resolve overrides between methods. This will require an extra step after all files have been processed, which aims to find method overrides. To this effect we will have to navigate class hierarchies and compare method names and arguments. Arguments could be stored in `MethodStats`, or be retrieved from the AST through a reference.

CM and CC (Shotgun Surgery) both require finding all usages of the measured method. This would require a second pass on the AST: one to find all user-defined methods, the other to find their usages. CM and CC could then be stored in the DS and retrieved by rules. This expensive second pass should be optional and performed only in the case CC or CM are needed.