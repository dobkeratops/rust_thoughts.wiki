- see [[potential workarounds]], are there workflows that will fix it for me?
- see [[rust wishlist]], the features I would like to see added
- see [[https://github.com/dobkeratops/compiler]], my own attempt at 'my perfect language' , but a single-user language is un-economical. I can use this to illustrate ideas.

# What I like about Rust over C++:-

* nice blend of [functional](https://en.wikipedia.org/wiki/Functional_programming) & [OOP](https://en.wikipedia.org/wiki/Object-oriented_programming) feel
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
  - safe/unsafe blocks are a really nice idea.

* separation of struct / impl, adding impls (like extention methods)

# Why I don't use rust 

* productivity: safety vs rapid development:
  - i need to write debug code *anyway*, e.g. visualisation of intermediate states, making sure encoders and decoders match.
  - when these things work it's much less likely there are memory problems.
  - memory problems are nowhere near my biggest issue.
  - the biggest issue is navigation and higher level logic.
  - C++11, C++1y closes the gap a little (if you use smart pointers and refs..)
  - even using raw pointers in an encapsulated manner isn't so different to safe/unsafe blocks.

* losing use of C++ knowledge.
  - even though I conceptually prefer <code>ident:type</code>, i still read <code>type ident</code> 
  - i can still get more done in C++ without an IDE due to familiarity
  - The advantages of moving to another language must offset the extra time spent scouring documentation for things I already know how to do in C++.
  - various changes mean you can't have 1:1 mapping with C++ library names
  - learning libraries is sometimes more important than learning a language.

* Lack of IDE integration 
  - not a criticism of the language itself, just down to userbase/momentum,
  - key features: 'dot-autocomplete', 'jump-to-definition'
  - ultimately to 'get stuff done', these IDE features seems to count for more than the language.

* Trait names being part of the namespacing
* Traits being *compulsory*
  - given the compulsory directory-tree namespacing , it seems like overkill
  - What I'd have preferred is you just write 'impl Foo { fn .... }' and traits gather these
  - cowboy::draw example.. why not just name the functions better when there is clash
    - clash will not be universal, because not all traits are used together.
    - over reserve short function names for 
    - important/popular libraries would be tested together and clashes emerge quickly.
  - Having to name traits disrupts my mental flow, I want to think about functions only.
    - end up making single-function traits
  - I find adhoc overloading for C++ maths types very convenient.

* Module system
  - very dissapointing after the promise of escaping C++ header-files
  - combined with traits, compulsory universal deep name spacing feels like overkill
  - mental swap of absolute and relative paths 
  - can't quite remember what the optimum way of making a common set of 'usings' is (super::* ??)
  - Seemed to make moving code between locations very hard.

* 'can't implement other crate traits for other crate types crates' / trait impl restrictions
  - seemed to restrict extendability
  - back to incentive to 'roll own stuff' for control, if you cant transparently extend the work of others
  - behaviour I'm after is C++ with UFCS

* Some conventions stab me in the eye
  - repurposing 'new' as name of constructor instead of an allocation operator.. 
    -e.g. writing <code>Vec3::new(x,y,z)</code> is absolutely grotesque and had me looking at 'tuple structs' instead.
      - 
    -should have kept it as a potential keyword and gone with 'init','create' or whatever, 
    - even T() seemed to actually work since the syntax between type & functions is unambiguous
      - Foo{..i'm a struct init..}    
      - Foo(.. i'm a function call..)
      - as it's unambiguous with a context-free-grammar, an editor can also syntax highlight it to make it even more visually obvious.

  - snake_case_stuff .. I like camelcase
    - and when reverting to simple editors , I'm also still drawn to prefixedCamelCase for text-based autocomplete (e.g. as used by gl api)
  - whats going on with 'box'ing operator.. intuition suggests it should be possible to extend a new-like keyword (like placement new on steroids)

* float/ord issue
  - need a type which is 'non-nan-float'