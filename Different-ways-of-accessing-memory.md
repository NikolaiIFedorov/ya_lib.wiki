In C++ there are two main ways to get to an objects memory.

The first method achieves that by accessing the memory directly:
```
int object = 5;

int newObject = object;  // Reads objects memory directly
```
The second method works by storing the objects address and then using it to get to the objects memory:
```
int object = 5;
int* pointer = &object;    // Stores the adress of the object

int newObject = *pointer;  // Reads the objects memory through the pointer
```
The method works through Pointers. 

A pointer is an object which stores the address of a different object. Since addresses are constant - under normal circumstances - this allows object access through the pointer, even if the object value changes.
```
//.        Memory:  empty
int object = 0;  // | adress: object, value: 0 |
object = 5;      // | adress: object, value: 5 |
```
However, pointers need to store the address somewhere, which is why they have an overhead of 8 bytes. Not only that, the object access is less direct.

So despite all that, what are it's uses cases where it's a worthy tradeoff?

The first use case is more efficient copying for heavier objects. For example, an `std::vector<int>` has at 24 bytes worth of overhead. 
That is more than the pointers 8 bytes, so it's better to copy it through a pointer.

Another use case is when you want a handle for a value that is changing. The pointers unique trait of storing the address instead of the value allows it to keep track of an object even when it's changing.
```
int object = 0;
int* handle = &object;
std::cout << *handle;  // Logs 0

object = 5;
std::cout << *handle;  // Logs 5
```
The same usecase can be achieved through a different but similair method. Unlike the Pointer, the approach does not create anything new in memory, and it does this through the reference.
```
void function(int& reference);

//           Memory:  empty
int object = 0;    // | object |
function(object);  // | object |
```
Despite function creating a new variable reference, it does not allocate any new memory. How does that work?

During compilation, when the compiler plans to add a variable gets allocated into memory, it doesn't simply add the data into memory. The compiler needs to reference it somehow, which is why it has a table between variable name and memory location.
```
void function(int& reference);

//           Memory:  empty       Table: empty
int object = 0;    // | object |  Table: | name: object, address: 1 |
function(object);  // | object |  Table: | names: object, reference, address: 1 |
```
So when `object` gets passed down to `reference`, `object` and `refrence` are the same object, but the object has an address of both `object` and `reference`.
```
void function(int& reference);

//           Memory:  empty
int object = 0;    // | adress: object, value: 0 |
function(object);  // | adress: object, reference, value: 0 |
```

This is why references is usually the most efficient method for passing down data.