see [[potential workarounds]]
see [[rust wishlist]]

# What I like about Rust over C++:-

* nice blend of functional & OOP feel
  - Nice lambda syntax
  - inlineable lambdas can still be typed
  - 'everything is an expression'
  - immutable by default

* Match
  - combined with the above.. this is absolutely amazing

* 2way type inference
  - back in C++ I definitely notice it's limitation of forward-only
    - especially with 
  - ( i wish C++ had 'decltype(return)' at least..)

* Macro system
  - handling reflection use cases, writing serializers,bindings to shader params etc in C++ is so annoying

* Move semantics seem more natural having been in the language from the start.
  - vs std::move() malarkey in C++

* Tagged unions
  - great for message passing code etc.

* no header files

* trait generic-bounds / trait-object vtable symmetry
  - neat concept.

* a few other syntax tweaks
  - tuples for multiple return values/parameter grouping without needing to always name structs
  - fn foo() is very easy to grep
  - better use of [] r.e. array initialisers

* Idea that safety would make collaboration easier
  - easier to trust remote contributions with more errors eliminated by the compiler.

* separation of struct / impl, adding impls (like extention methods)

# What I didn't Like about rust 

* losing use of C++ knowledge. 
  - The advantages of moving to another language must offset the extra time spent scouring documentation for things I already know how to do in C++.
  - various changes mean you can't have 1:1 mapping with C++ library names

* Lack of IDE integration 
  - not a criticism of the language itself, just momentum.
  - losing 'dot-autocomplete', 'jump-to-definition'
  - ultimately to 'get stuff done', the IDE counts for more.

* Trait names being part of the namespacing
* Traits being *compulsory*
  - given the compulsory directory-tree namespacing , it seems like overkill
  - What I'd have preferred is you can just write 'impl Foo { fn .... }' and traits just bound these
  - cowboy::draw example.. why not just name the functions better when there is clash
    - clash will not be universal, because not all traits are used together.
    - over reserve short function names for 
  - Having to name traits disrupts my workflow, I want to think about functions only.
    - end up making some single-function traits
  - I find adhoc overloading for C++ maths types very convenient.

* Module system
  - very dissapointing after the promise of escaping header-files
  - combined with traits, deep names pacing feels like overkill
  - mental swap of absolute and relative paths 
  - can't quite remember what the optimum way of making a common set of 'usings' is (super::* ??)
  - Seemed to make moving code between locations very hard.

* 'can't implement other crate types for other crates'
  - seemed to restrict extendability
  - back to incentive to 'roll own stuff' for control, if you cant transparently extend the work of others

* Some conventions stab me in the eye
  - repurposing 'new' as name of constructor instead of an allocation operator.. should have kept it as a potential keyword and gone with 'init','create' or whatever, even T() seemed to actually work since the syntax between type & functions is unambiguous T{..i'm a struct init}  T(.. i'm a function call..)

  - snake_case_stuff .. I like camelcase aswell
    - reverting to simple editors , I'm drawn to prefixedCamelCase for text-based autocomplete (e.g. as used by gl api)

* float/ord issue
  - need a type which is 'non-nan-float'