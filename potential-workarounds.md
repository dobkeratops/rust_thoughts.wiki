## traits & naming 
### frustration

* So I want to write code thinking purely about *functions*; having to name traits aswell is annoying. Naming is hard, I prefer things to be anonymous rather than potentially badly named. I want a language to provide as much scope as possible to *avoid* naming (so I like Rust Tuples, and anonymous functions. But I also like C++ default parameters and overloads, i'd really like default arguments for automating a bunch of related function types)


* The fact that filenames are baked into the module name. 

I definitely like escaping C++'s confusion between a struct and namespace, but sometimes it does seem nice that a struct is also it's own namespace. (sometimes you end up with an extra nesting level it seems)

* too much micromanagement work
  * combined with deep namespacing/using it began to feel like this was just as bad as header files.

### Workarounds

making a 'universal'/'everything' trait
then I don't 'think about it'. just stuff everything here.
still it's a bit like a 'header file' but only needs to be done once per 'potentially overloadable thing'

could this be manually maintained to accumulate properly separated traits as they develop

e.g.

initially 
   trait Everything : {
      fn kitchen_sink(&self){unimplemented!()}
      fn foo(&self){unimplemented!()};
      fn bar(&self){unimplemented!()};
   }

later
   // now 'kitchen sink' functionality is clearer
   trait Kitchen {
      fn kitchen_sink();
      fn kitchen_foo();
      fn kitchen_bar();
   }
   trait Everything : KitchenSink+Num+Show+...{
      fn foo();
      fn bar();
   }
