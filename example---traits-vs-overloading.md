Nothing to do with safety; I find the system of overloading and hence creating custom types in C++ (such as n-d arrays or types for geometry etc) much more straightforward to use;

Comparison of creating index operators for a 2d array type  in C++ and Rust:-

    // C++ version - the ‘noise’ appears once

    template<typename T>
    class ...{
    ..
       const T& operator[](int2 pos) const{
          return this->data[this->linear_index(pos)];
       }
       T& operator[](int2 pos){
           return this->data[this->linear_index(pos)];
       }
    }



    // Rust version - the ‘noise appears twice, and is much heavier the second time.
    //not just typing, but more mental effort to get it right.

    impl<T:Clone> ops::Index<(i32,i32)> for Vec2d<T>{
        type Output=T;//Vec2d<T>::;
        fn index(&self, ii:(i32,i32))->&Self::Output {  
            return &self.data[self.linear_index(ii))];
        }
    }

    impl<T:Clone> ops::IndexMut<(i32,i32)> for Vec2d<T>
        where Vec2d<T>:ops::Index<(i32,i32), Output=T>{ 
        fn index_mut(&mut self, ii:(i32,i32))->&mut Self::Output {
            return &mut self.data[self.linear_index(ii)];      
        }
    }