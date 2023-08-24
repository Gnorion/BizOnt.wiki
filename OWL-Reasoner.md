* [Prolog Examples](https://github.com/AionNext/BizCod/wiki/Prolog-Examples)
* [More on RDG Triples - an example](https://github.com/Gnorion/BizVR/wiki/Defining--RDF-Triple-Processing-Using-Decision-Tables)
# OWL Reasoner
Suppose we have these RDF triples
```
Subject          Predicate        Object
Mary                isa           woman
woman               isa           female
female              can           give birth
```
Then we can define a rule  of the form `if X isa Y and Y isa Z then X isa Z `(given that **isa** is transitive).

Such a rule is entirely generic and operates on the **relationships** regardless of the actual data values involved.

Such a rule can then deduce that `Mary isa female`

Here's how that would look in a BizVR Decision Table:

![image](https://user-images.githubusercontent.com/75703354/196325986-343f4564-28a0-4b86-9b56-e0ee23734499.png)

If we add this rule `if X isa Y and Y can Z then X can Z`

Then we will be able to deduce that Mary can give birth.

In general subjects and objects may be literals, specific instances of classes or entire classes (and potentially categories)

Some predicates are reflexive eg `Tom hasSibling Jim`implies `Jim hasSibling Tom` 

and some are not eg `Tom hasSister Mary` does not imply that `Mary hasSister Tom`

# More Examples

`For all x and y where x is a parent of y and y is a parent of z we can deduce that x is a grandparent of z`
```
binding:    {x,y in RDF where predicate='parentOf', x.object=y.subject}
action:        RDF.new(x.subject,'grandparentOf',y.object)
```

