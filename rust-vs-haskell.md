What I prefer in Haskell to Rust:-

- Module System
-- coming from C++, the way 'import' works there is more intuitive, and what I expected the 'world beyond header files' to be. I wasn't expecting the split of 'use'/'mod' etc. I'm sure the name spacing could still be done somehow e.g. go on distance (search the current path, then go back one etc, and make it an error when ambiguous)

- HKT obviously.

- Whole program type inference
-- yes, it doesn't scale if you use *no* type signatures. But that also doesn't mean it isn't helpful. It is very pleasing and convenient to be able to write 'helper functions' without the whole signatures, and sometimes one-liners are clear enough

- currying 
-- rusts |x|foo(a,x) is a reasonable compromise.. only 4 extra characters. Still, either currying or 'default/named args' to leverage 'arity' would be nice.

- 'where expressions'
-- i hacked these into my pet language aswell. very convenient to read and write. inverse of 'let..in'. the ordering in an imperative language might get freaky but the greater elegance would win IMO.

What I prefer in Rust over Haskell:-

- no garbage collector; C++ performance
- overall model of "eager-eval, but with decent immutability" is a more practical compromise.
- C++ derived syntax is more familiar (just allow more inference, and you wont see so many messy anglebracket-hell type signatures)
- the fact you have C style structs with field accessors that are sane.
- (minor) tuple accessors are handy too