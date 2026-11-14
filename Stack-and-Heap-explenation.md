How does memory get managed?

To answer that question, let's analyze this code snippet:

```
void function2(int arg2){
  //Some code
  return;
};

void function1(int arg1){
  function2(arg1);
  return;
};

int main() { // Code starts executing here
  function1(5);
  return 0;
};
```

Let's look at the memory allocation sequence.
1. `function1` initializes `arg1`. `arg1` gets allocated into memory
2. `function2` initializes `arg2`. `arg2` gets allocated into memory
3. `function2` returns so `arg2` goes out of scope. `arg2` gets deallocated from memory.
     -  When an object goes out of scope, Compilers can use that fact to know that it's safe to deconstruct it.
4. `function1` returns so `arg1` goes out of scope. `arg1` gets deallocated from memory.

Notice how `arg1` and `arg2` deallocation follows their allocation order in reverse.
```
// Memory state history:
/*1: */ void function1(int arg1){  // | arg1[5] |            (arg1 allocates)
/*2: */ void function2(int arg2){  // | arg1[5] | arg2 [5] | (arg2 allocates)
/*3: In function2 */ return;       // | arg1[5] |            (arg2 deallocates)
/*4: In function1 */ return;       // | |                    (arg1 deallocates)
```

This pattern allows memory to follow a very simple algorithm:
 - on object allocation: push it to the back of the memory list
 - on object deallocation: pop the back of the memory list

```
std::vector<data> dataList; // Memory
// A vector is a series of objects.

/*on object allocation*/       dataList.pushback(object);
/*on any object deallocation*/ dataList.popback();
```

This storage approach is known as Stack. Stack stores objects that are available locally. So, each function will receive it's own Stack.

Compared to other memory approaches, Stack is faster due to it's simplicity. 

But the downside of the simplicity is that nothing is factoring in for memory being limited.
This is why compilers assign a size limit to Stack - to guarantee that it'll never get too big.

But to put assign a size limit for Stack, the compiler needs to know the maximum size the Stack needs. That is why anything allocated to Stack needs it's size to be known compile time.

But, if that's true, what makes a vector or string possible? Connect them to a runtime input and it's likely their size will change - meaning their size can never be known compile time. 

For this reason, the majority of resizable objects lives on a different kind of storage, known as Heap. 

Heap can be thought of as the opposite of Stack. 
For starters, it has a dynamic size. This benefit has the downside of having a more complex allocation algorithm, as it has to factor in for stuff like 
 - where can the object fit in?
 - is there enough space to allocate object in the first place?

Stack does not have to consider these questions, because the compiler can guarantee it's memory structure is uniform and will never request more space.

But Heap also has a subtler downside. To demonstrate it, let's look at this code snippet:

```
std::vector<int> first;   // Stack list: | first |
std::vector<int> second;  // Stack list: | first | second |

first.reserve(20);
```

`first.reserve(20)` changes how much space is allocated for `first`. It does that by deallocating it, and allocating it back with the new size.

For Stack, deallocating means removing the last object on the list. In that case, that is `second`, which is the wrong object. 

So, Stack's algorithm can't handle the code snippet. This is why Heap uses a different algorithim.
It directly maps each variable to a memory location. So, when it needs to deallocate an object, it references it directly.
That also gives it the downside of slower allocation and deallocation than Stack.

But, that also gives Heap a unique trait. Heap can store objects with a dynamic lifetime. Meaning, if the developer wants to manage lifetime themselves, they must do it through Heap.

```
int main(){
  // Some code

  int integer = new{4}; // Creates an int on heap
  // Some more code
  delete integer; // De allocates integer from heap

  // Even more code
};
```

This trait is important when it comes to multi threading. To demonstrate why, let's consider two threads:

```
void thread1(){
  int data1;
  return;
};

void thread2(){
  int data2;
  return;  
}
```

Can these threads share the same stack? 

They can't, for the same reason why Heap can't reuse Stack's allocation algorithm. If the two threads are out of sync, then the stack list would look like this:

```
//                Stack list:   | |               (empty)
/*1. */           int data1; // | data1 |         (data 1 allocates)
/*2. */           int data2; // | data1 | data2 | (data 2 allocates)
/*3. in thread1*/ }; return; // | data1 | data2 | (data 1 wants to dealocate)
```

On step 3, `data1` needs to deallocate. 

For Stack, that would mean removing the last item on the list. During that step, that is `data2`. So, it would deallocate the wrong object.

This issue is similar to why stack could not store a vector - it's an object with potentially dynamic lifetime. For this reason, each Thread receives it's own Stack.

But Heap? Heap is fine with storing dynamic objects, so the threads share the same Heap.