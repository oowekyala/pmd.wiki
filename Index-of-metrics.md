
# Index of all metrics with implementation notes

### Description format
This table describe every metric that should be implemented, with the following information:
* **Metric:** Short name
* **Full name**
* **Class:** if the metric can be computed on a class, then a boolean indicates whether it supports abstract classes or not
* **Operation:** if the metric can be computed on an operation (method or constructor), then a boolean indicates whether it supports abstract operations or not
* **Short description**
* **Implementation strategy**
* **Dependencies:** the metrics which are used in the computation of this metric
* **Needs TR:** tags metrics which require Type Resolution to resolve attribute access and method invocation.

### Index

Metric  | Full name | Class | Operation | Short description | Implementation strategy| Dependencies | Needs TR 
:------:|:---------:|:----------------:|:--------------------------------------:|-------------------|--------------------|:---:|:---:|
**For identity disharmonies**|
ATFD    | Access to Foreign Data | 1 | 0<sup>[1](#atfd)</sup> | Number of foreign fields accesses directly or via accessors | Signature matching (best option) or AST exploration | |(Y)
CYCLO   | McCabe's Cyclomatic Number|  | 0 | Number of linearly independent paths through an operation | AST visitor, which could be directly adapted from the one existing in `StdCyclomaticComplexity` for instance.
FDP | Foreign Data Providers |  | 0|The number of classes in which the attributes accessed<sup>[3](#atfd-comply)</sup> are defined | Signature matching, counting unique classes accessed<sup>[4](#fdp)</sup> | |Y
LAA | Locality of Attribute Access | | 0 | Number of attributes from the method's definition class divided by the total number of attributes accessed<sup>[3](#atfd-comply)</sup> | Signature matching (best option) or AST exploration ||(Y)
LOC | Lines Of Code | | 0 | Number of lines of code including blank lines and comments | Just use the AST node to get the line numbers of first and last statement
NOAM | Number of Accessor Methods | 0 | | Number of accessor (getter and setter) methods of the class | Signature matching
NOAV | Number of Accessed Variables | | 0 | Total number of variables accessed (including parameters, local, instance and class variables)| Signature matching (best option) or AST exploration ||(Y)
NOPA | Number of Public Attributes | 0 | | Number of public attributes of a class | Signature matching on fields
TCC | Tight Class Cohesion | 0 || Number of method pairs of a class that access in common at least one attribute on the measured class| AST exploration
WMC | Weighted Method Count | 0 || Sum of the statistical complexity for all methods | Sum of CYCLO for all methods| CYCLO
WOC | Weight of a Class | 0 || Number of non-accessor public methods divided by the total number of public members | Signature matching
**For collaboration disharmonies** |
CC  | Changing Classes  || 1| Number of classes in which the methods that call the measured method are defined in | See [analysis](#analysis) below.  ||Y
CDISP | Coupling Dispersion|| 0| Number of classes in which the operations called from the measured operation are defined, divided by CINT  | See [analysis](#analysis) below.  | CINT|Y
CINT | Coupling intensity | | 0 | Number of distinct operations called by the measured operation | AST exploration ||Y
CM | Changing Methods | | 1| Number of distinct methods that call the measured method|See [analysis](#analysis) below. ||Y 
MAXNESTING |Maximum Nesting Level || 0 | Maximum nesting level of control structures | AST exploration
**For classification disharmonies** |
AMW     | Average Method Weight | 0 || The average static complexity of all methods in a class.  | Average of CYCLO for all methods | CYCLO
BOvR  |Base Class Overriding Ratio|0||Number of methods in the measured class that override methods from the base class<sup>[5](#bovr)</sup>, divided by the total number of methods in a class | See [analysis](#analysis) below.
BUR | Base Class Usage Ratio | 1 || Number of inheritance-specific members used by the measured class, divided by the total number of inheritance-specific members from the base class | Signature matching (best option) or AST exploration ||(Y)
NAS | Number of Added Services | 1||Number of public methods that are not overriden from the ancestor classes | See [analysis](#analysis) below.
NOM | Number of Methods | 1 | | Total number of methods of a class | Signature matching
NProtM | Number of Protected Members | 1 || Number of protected methods and attributes of a class | Signature matching
PNAS | Percentage of Newly Added Services |1|| Percentage of non-overriden methods | NAS divided by number of public methods (signature matching) | NAS

### Notes
* <a name="atfd">1</a> : There remains a doubt on whether constructors should be measured too (the book is unclear on that point)
* <a name="cyclo">2</a> : For a DF graph, CYCLO = N_edges - N_nodes + 2
* <a name="atfd-comply">3</a> : Both direct attribute accesses and accessor calls are counted
* <a name="fdp">4</a> : Counting unique classes could be a method of the data holder
* <a name="bovr">5</a> : Methods overriding an interface-provided method do not count. We only count redefinitions from a superclass.

### Analysis

Finding an implementation strategy for each metric sheds clearer light on what the scope of the initial AST analysis should be, and what the holder data structure should contain.
* **Signature matching** and AST exploration seem to be powerful enough to compute (or help compute) most metrics. Storing the signatures of all methods and fields in the DS appears necessary.
* The use of the Data Flow Analysis framework to calculate CYCLO and MAXNESTING does not seem the best option for the moment. We'll use AST visitors for this iteration, and perhaps use DFA in the future if it appears sensible
* Many metrics rely on finding the attribute accesses or operations used by a measured method. Providing a utility method that **finds these usages** could help us reuse code and make the metrics' code cleaner. One drawback is that this method would necessarily **rely on Type Resolution**'s ability to resolve attribute accesses and method invocation.
* CM and CC (Shotgun Surgery) both require finding all usages of the measured method. This would require a ***second pass* on the AST**: one to find all user-defined methods, the other to find their usages. CM and CC could then be stored in the DS and retrieved by rules. This expensive second pass should be optional and performed only in the case CC or CM are needed.
* NAS, PNAS and BOvR (Tradition-Breaker) need to **determine whether the methods of a class override a previous definition** or not. The determination of method override could be aided by type resolution and reflection, to find the class that defines the method.  The inverse case is also true: CDISP (Intensive/Dispersed Coupling) needs to **know if a definition is overriden**. These problems could be solved if we stored the name and class of the method that a method overrides. This would need every overload to have a unique name (either storing its arguments (space-intensive) or using a number and storing a callback to its AST node to check its arguments later on (time-intensive)). Either way we would have to add an extra step to the DS filling operation, which would resolve overrides. To this effect we would check all methods in derived classes and compare their names and arguments to methods defined in superclasses.
* The name of the direct superclass of each class should be mentioned in `ClassStats` to help computation of inheritance-related metrics. The names of direct subclasses should be stored as well to compute CDIST and find overrides. In effect that would allow us to navigate the hierarchy of a class up and down.