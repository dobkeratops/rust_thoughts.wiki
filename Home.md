- see [[potential workarounds]], are there workflows that will fix it for me?
- see [[rust wishlist]], the features I would like to see added
- see [[https://github.com/dobkeratops/compiler]], my own attempt at 'my perfect language' , but a single-user language is un-economical. I can use this to illustrate ideas.

[[rust vs haskell]]

# What I like about [Rust](https://www.rust-lang.org/en-US/) over [C++](https://en.wikipedia.org/wiki/C%2B%2B):-

* nice blend of [functional](https://en.wikipedia.org/wiki/Functional_programming) & [OOP](https://en.wikipedia.org/wiki/Object-oriented_programming) feel
  - Nice [lambda](https://en.wikipedia.org/wiki/Anonymous_function) syntax
  - inlineable lambdas can still be typed
     - [see details](https://doc.rust-lang.org/book/closures.html)
  - '[everything is an expression](https://en.wikipedia.org/wiki/Expression-oriented_programming_language)'
  - [immutable](https://en.wikipedia.org/wiki/Immutable_object) by default

* globals being 'unsafe'
  - one of the fussy restrictions I do buy into, r.e. modularity & multithreading

* [Match](https://doc.rust-lang.org/book/match.html)
  - combined with the above.. this is absolutely amazing

* [2way type inference](https://en.wikipedia.org/wiki/Hindley–Milner_type_system)
  - back in C++ I definitely notice it's limitation of forward-only
    - especially when passing lambdas functions 
  - ( i wish C++ had 'decltype(return)' at least..)

* [Rust Macro system](https://doc.rust-lang.org/book/macros.html)
  - handling reflection style use cases, writing serializers,bindings to shader params etc in C++ is so annoying

* [Move semantics](https://en.wikipedia.org/wiki/C%2B%2B11#Rvalue_references_and_move_constructors) seem more natural having been in the language from the start.
  - vs <code>std::move()</code> malarkey in C++

* [Tagged unions](https://en.wikipedia.org/wiki/Tagged_union)
  - great for message-passing code etc.

* no [header files](https://en.wikipedia.org/wiki/Header_files)

* [trait](https://doc.rust-lang.org/book/traits.html) generic type bounds / [trait-object vtable](https://doc.rust-lang.org/book/trait-objects.html)  symmetry
  - neat idea.

* a few other syntax tweaks
  - [tuples](http://rustbyexample.com/primitives/tuples.html) for multiple return values/parameter grouping without needing to always name structs
  - <code>fn foo()</code> makes it very easy to grep function definitions
  - better use of [] r.e. [array initialisers](http://rustbyexample.com/primitives/array.html)

* Idea that safety would make collaboration easier
  - easier to trust remote contributions with more errors eliminated by the compiler.
  - safe/[unsafe](https://doc.rust-lang.org/book/unsafe.html) blocks are a really nice idea.

* separation of <code>struct</code> / <code>impl</code>, adding impls (like [extention methods](https://en.wikipedia.org/wiki/Extension_method))

# Why I don't use Rust 

* productivity: safety vs rapid development:
  - [explained very well by jonathan blow's critique of rust in his ideas on a language for games](https://www.youtube.com/watch?v=TH9VCN6UkyQ&list=PLmV5I2fxaiCKfxMBrNsU1kgKJXD3PkyxO)
  - **i need to write 'debug code' anyway**, e.g. visualisation of intermediate states, making sure **encoders** and **decoders** match, making sure interactions of **events** are handled properly, etc. This is about logic, not memory problems. memory problems are comparatively easy to fix. 

  - the extra 'noise' of rust makes writing debug code take much longer, hence doing overall suffers drag.. it seems actually worse than the 'noise' of C++.

  - when the logic works correctly, it's much less likely there are memory problems.
  - [memory problem/pointer bugs](https://en.wikipedia.org/wiki/Dangling_pointer) are nowhere near my biggest issue.
  - C++11, C++1y closes the gap a little (if you use smart pointers and refs..)
    - see [modern c++](https://herbsutter.com/elements-of-modern-c-style/)
  - maybe using [raw pointers](https://en.wikipedia.org/w/index.php?title=Raw_pointer) in an [encapsulated manner](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) isn't so different to safe/unsafe blocks.

* losing use of C++ knowledge.
  - even though I conceptually prefer <code>ident:type</code>, i still read/write <code>type ident</code> faster
  - i can still get more done in C++ without an IDE due to familiarity
  - The advantages of moving to another language must offset the extra time spent scouring documentation for things I already know how to do in C++.
  - various changes (overloading,trait namespacing) mean you can't have 1:1 mapping with C++ library names
  - learning libraries is sometimes more important than learning a language.

* Lack of [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) integration 
  - not a criticism of the language itself, just down to userbase/momentum,
  - key features: 'dot-autocomplete', 'jump-to-definition'
  - this is an 'online intelligent assistant' scouring documentation for you
  - discovery (navigating complex APIs such as Vulkan) is one of the biggest issues in coding.
    - you cannot remember everything, nor should you. you have an intuition of what you want to do, then the language/compiler helps you fill in the details.
    -overloading and conversion operators allow C++ to find some of those function calls for you.. 'i have these types, i want that one.. find the right function ..'
      - the extra noise of traits makes creating new types in Rust heavier work
      - but the ease of creating types in C++ lets you leverage the automatic searches the compiler can do more-
      - 'say it with types' then the overload does more work for you.
  - ultimately to 'get stuff done', these IDE features seems to count for more than the language.
  - [see discussion](https://www.reddit.com/r/rust/comments/6f06ql/rust_ide/)
    - perhaps plugins for the [xi editor](https://github.com/google/xi-editor) could result in an all-rust IDE

* Trait names being part of the namespacing
* Traits being *compulsory*
  - [see discussion](https://www.reddit.com/r/rust/comments/2n6ixn/abstract_algebra_traits_escaping_the_paramter_hell/)
  - [[example - traits vs overloading]]
  - given the compulsory directory-tree namespacing , it seems like overkill
  - What I'd have preferred is you just write 'impl Foo { fn .... }' and traits gather these
  - <code>cowboy::draw</code> example.. why not just name the functions better when there is clash
    - clash will not be universal, because not all traits are used together.
    - over reserve short function names for 
    - important/popular libraries would be tested together and clashes emerge quickly.
  - Having to name traits disrupts my mental flow, I want to think about functions only.
    - end up making single-function traits
  - I find adhoc operator & [function overloading](https://en.wikipedia.org/wiki/Function_overloading) for C++ maths types very convenient. 

* [Rust's Module system](https://doc.rust-lang.org/book/crates-and-modules.html)
  - [see discussion](https://users.rust-lang.org/t/the-rust-module-system-is-too-confusing/8715)
  - [see discussion](https://gist.github.com/DanielKeep/470f4e114d28cd0c8d43)
  - Seemed very dissapointing after the promise of escaping C++ header-files
  - combined with traits, compulsory universal deep name spacing feels like overkill
  - mental swap of absolute and relative paths 
  - can't quite remember what the optimum way of making a common set of 'usings' is (do them all in the project root and 'use super::*' upward.. or make a 'mod common' and 'use common::*'  ??)
  - Seemed to make moving code between locations hard.
  - (maybe with the glob import bugs fixed this is easier? I must re-asses)
  - was kind of expecting a unified 'use/import' syntax, 
    - 'import <module_name> [as alias]'

* 'can't implement other crate traits for other crate types crates' / trait impl restrictions
  -example - not being able to impl index<i32> for Vec, have to make a new type to do it
  - seemed to restrict extendability
  - back to an incentive to 'roll own stuff' for control, if you cant transparently extend the work of others
  - **behaviour I'm after is C++ with [UFCS]**(http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4174.pdf)
    - I originally thought rust would do this, but between various restrictions and trait-noise.. it's nowhere near.

* Some conventions stab me in the eye
  - lots of :: :: :: 
  - in C++ overloading does a lot of the 'narrowing down' 
  - repurposing 'new' as name of [constructor](https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming)) instead of an [allocation operator](http://en.cppreference.com/w/cpp/memory/new/operator_new).. 
    - for example, writing Vec3::new(x,y,z) is absolutely grotesque and had me looking at '[tuple structs](https://doc.rust-lang.org/book/structs.html#tuple-structs)' instead.
      - Don't like having the ambiguous draw between these two forms.
    - IMO, should have kept it as a potential [keyword](https://en.wikipedia.org/w/index.php?title=Keyword_(computer_programming)&redirect=no) and gone with 'init','create' or whatever, 
    - even T() seemed to actually work since the syntax between type & functions is unambiguous
      - Foo{..i'm a struct init..}    
      - Foo(.. i'm a function call..)
      - as it's unambiguous with a [context-free-grammar](https://en.wikipedia.org/wiki/Context-free_grammar), an editor can also syntax highlight it to make it even more visually obvious.

  - snake_case_stuff .. I like CamelCase
    - and when reverting to simple editors(e.g. [emacs](https://en.wikipedia.org/wiki/Emacs)) , I'm also still drawn to prefixedCamelCase for text-based autocomplete (e.g. as used by gl api)
  - whats going on with 'box'ing operator.. intuition suggests it should be possible to extend a new-like keyword (like placement new on steroids)

* float/[Ord](https://doc.rust-lang.org/std/cmp/trait.Ord.html) issue
  - need a type which is 'non-[NaN](https://en.wikipedia.org/wiki/NaN)-float'
  - see also [partial ord](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html)