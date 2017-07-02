* HKT
  - Should be useful for generic Smart Pointers?
  - e.g. C++ template-template parameters
  - to mimic patterns from haskell

* Placeholder Identifier, 
  - lack of IDE hence difficulty of finding library code is my biggest reason not to use rust today.
  - so improve 'ask-the-compiler' workflow until (harder) IDE support is better.
    - combined with it's type-inference it could do many things 'dot-autocomplete' can't.

  - inspired by [haskel holes workflow](https://ghc.haskell.org/trac/ghc/wiki/Holes) [see youtube](https://www.youtube.com/watch?v=52VsgyexS8Q) 
    - but for identifiers rather than types.

    - [see reddit discussion](https://www.reddit.com/r/rust/comments/4n6o9h/haskell_holes_workflow/)

  - e.g.  write   let x:Foo = _(y);
    - the compiler will fill '_' with a placeholder identifier, and proceed to type check assuming it works
    - it will type check as far as possible
    - then it will report the signature of '_', and potential symbols that match.

  - variations on the suggestion:-
    - if '_' is deemed too useful/overused, it could be a compiler option with given symbol
    - maybe *all* unmatched symbols could be treated the same way, then the given characters used to narrow suggestions


  - Could also allow new IDE tools
    -imagine the IDE collecting the suggestions and putting them in dropdown menus from the placeholders 

* Allow Whole program type inference

  - would cut down on the noise for writing small helper functions,
  - yes it doesn't scale but surely you can always go back and add the types/constraints later when needed
  - what about full inference internally to a module
  - I follow the logic that types for most signatures is the best compromise, but sometime it would help
  - Don't want to mentally switch between functions and macros for small helpers; one interface does both jobs.

* Global unsafe compiler flag

  - just disable the borrow checker (or reduce it to 'warning')
  - for rapid prototyping, also sometimes code is safe but not provably safe line by line.


* IDE support
  - dot-autocomplete/jump-to-def for productivity when working with big libraries and sourcebases


* Compile time checked version of 'unimplemented!()' or 'unreachable!()'
  - if a function who's body is just this is called, give the error at compile-time
  - for my 'trait over-estimate' idea (make kitchen sink traits,'everything trait' then implement a subset)

* Default parameters, keyword arguments

  - [see reddit discussion](https://www.reddit.com/r/rust/comments/1zpzql/curryingpartial_function_application_or_trailing/)
  - Used to having at least trailing defaults in C++,
  - Very Envious of named parameters in other languages and rusts' fresh syntax space can surely support it.
  - very useful for GUI frameworks, AI frameworks.


* C fake OOP naming convention in the FFI

  - could we have a way to automatically map this simple naming convention:-
    - extern "C" Typename_functionname(Typename*,...)
    - == struct Typename{..} ; impl Typename { fn functionname(&self) }
  - Then encourage other languages to do the same .. Go,D, maybe even C++ itself..

  - maybe there would be a nice way to generate mappings to allocation/creation/destructor/de-init calls
  - (or is there a macro way to do this??) 
  - At the moment, C FFI is the lowest-common-denominator for interfacing C/C++ <-> Rust, this would be one step up

* Method macros
  - [see reddit discussion](https://www.reddit.com/r/rust/comments/6eegy3/macros_method_call_syntax/)
  - rust macros are awesome,
  - if intended not as a 'hack' , would be nice for symmetry with method call syntax.
  - $self:expr ...

* Option for traits to not feature in their function's namespace, or allow 'plain impls' to be reachable in generic code?

* For .. else  , break with return value
  - similar to this request ,[see discussion](https://github.com/rust-lang/rfcs/issues/545)
  - complete the idea that 'every block is an expression'.
  - unusual but quite intuitive, and some other languages do it.
    - [see python support](http://book.pythontips.com/en/latest/for_-_else.html)

* Unbounded types map to an 'everything' or 'unspecified' trait *automatically* ?
   - could be filled out by a compiler plugin for my lazy workflow idea?
   - this trait could be empty by default if you don't want standard rust code using it.


* alternate impl syntax
   - <code>impl Typename<X,Y> : TraitName { fn foo(&self,x:X,y:Y){..}  }</code>
   - the swap in order between impl Trait for Type { .. } and the order in which the types appear is irritating. it's also more symmetrical with the impl Type {..}.   this was the original syntax, they shouldn't have changed it.