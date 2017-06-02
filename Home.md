What I like about rust over C++:-

* nice blend of functional & OOP feel
  - Nice lambda syntax
  - inlineable lambdas can still be typed
  - 'everything is an expression'
  - immutable by default

* Match
  - combined with the above.. this is absolutely amazing
* no header files

* Macro system
  - handling reflection use cases, writing serializers,bindings to shader params etc in C++ is so annoying

* trait / vtable symmetry
  - neat re-use.

* a few other syntax tweaks
  - tuples for multiple return values
  - fn foo() is very easy to grep

What I DONT Like about rust

* lose my familiarity with C++. 
  - The advantages of moving to another language must offset the extra time spent scouring documentation for things I already know how to do in C++.

* Lack of IDE integration 
  - not a criticism of the language itself, just momentum.
  - IDEs with 'dot-autocomplete', 'jump-to-definition' are worth maybe >2x in productivity 

* Trait names being part of the namespacing
* Traits being *compulsory*
  - given the compulsory directory-tree namespacing , it seems like overkill
  - What I'd have preferred is you can just write 'impl Foo { fn .... }' and traits just bound these
  - cowboy::draw example.. why not just name the functions better when there is clash
    - clash will not be universal, because not all traits are used together.
    - over reserve short function names for 

* Module system
  - very dissapointing after the promise of escaping header-files
  - the amount of 'using' and compulsory names pacing gets oppressive
  - mental swap of absolute and relative paths ( I can't remember which is which off hand)

* 'can't implement other crate types for other crates'


* Some conventions stab me in the eye
  - repurposing 'new' as name of constructor instead of an allocation operator
