* Placeholder Identifier, 
  - inspired by [haskel holes workflow](https://ghc.haskell.org/trac/ghc/wiki/Holes https://www.youtube.com/watch?v=52VsgyexS8Q) 
    - but for identifiers rather than types.

    - [see reddit discussion](https://www.reddit.com/r/rust/comments/4n6o9h/haskell_holes_workflow/)

  - e.g.  write   let x:Foo = _(y);
    - the compiler will fill '_' with a placeholder identifier, and proceed to type check assuming it works
    - it will type check as far as possible
    - then it will report the signature of '_', and potential symbols that match.

  - variations on the suggestion:-
    - if '_' is deemed too useful/overused, it could be a compiler option with given symbol
    - maybe *all* unmatched symbols could be treated the same way, then the given characters used to narrow suggestions

  - combined with it's type-inference it could do some things 'dot-autocomplete' can't.


* IDE support
  - dot-autocomplete/jump-to-def for productivity when working with big libraries and sourcebases


* Compile time checked version of 'unimplemented!()' or 'unreachable!()'
  - if a function who's body is just this is called, give the error at compile-time
  - for my 'trait over-estimate' idea (make kitchen sink traits,'everything trait' then implement a subset)

* Default parameters, keyword arguments

  - Used to having at least trailing defaults in C++,
  - Very Envious of named parameters in other languages and rusts' fresh syntax space can surely support it.
  - very useful for GUI frameworks, AI frameworks.

* Full program type inference

  - would cut down on the noise for writing small helper functions,
  - yes it doesn't scale but surely you can always go back and add the types/constraints later when needed
  - what about full inference internally to a module

* Global unsafe flag

  - just disable the borrow checker (or reduce it to 'warning')
  - for rapid prototyping, also sometimes code is safe but not provably safe line by line.


* Simplified C FFI naming convention

  - could we have a way to automatically map this naming convention:-
  - extern "C" Typename_functionname(Typename*,...)
  - == struct Typename{..} ; impl Typename { fn functionname(&self) }
  - (then encourage other languages to do the same)

* Method macros

  - rust macros are awesome,
  - if intended not as a 'hack' , would be nice for symmetry with method call syntax.
  - $self:expr ...

* Option for traits to not feature in their function's namespace, or allow 'plain impls' to be reachable in generic code?