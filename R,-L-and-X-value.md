In C++, what makes code execute consistently?

Suppose in this snippet:

```
int a = 0;
int b = 30;
a = b;
std::cout << a; //Logs a
```

Does `0`, or `30` get logged?

The answer to that question depends on what `a = b;` does.

`a` and `b` are both stored in memory, so does `b` get copied to `a`, or `a` to `b`?

During the 1970s, C answered that question by splitting the line into two expressions:

1. value to the left of  `=`, in this case `a`
2. value to the right of  `=`, in this case `b`

The developers of C decided that the right value gets copied to the left value.
So in this case, since `a` is the left value, `b` gets copied to it. 

This idea became so important that the terms got abbreviated, to just lvalue and rvalue.

But two decades later, C89 introduced the `const` keyword, which makes a given variable a constant - it can't be changed.
This broke the l/rvalue system, and to demonstrate why, let's modify the snippet a little:

```
const int a = 0;
a = 30;
```

Although `a` can be an lvalue, the rvalue can't be assigned to it because `a` is `const`. This means, just the l/rvalue system is not complete - it needs exceptions.

C89 solved that issue by doing exactly that - adding an exception, in the form of introducing mutable lvalue. Each non const variable becomes a mutable lvalue. 
Mutable lvalues are mutable; an rvalue can be copied to it. But the standard lvalue which gets applied to const variables don't have that ability.

Another decade later, C++98 refined the l/rvalue system by reworking their definitions to be centered around identity:

 - identity: something stable in memory, where you can take a reference (`&`) of it 
```
int &identityTest;

int variable;
identityTest = &variable; // Compiles, so variable has identity
identityTest = &30; // Does not compile, so 30 does not have identity
```

 - lvalue: has identity
 - rvalue: does not have identity. Compilers can then use this trait to know it's safe to deconstruct them once the line ends.

This distinction allows values to be 'typed'. For example, in this code snippet:

```
void example(int& lvalueFilter);

int lvalue;
example(lvalue); // Compiles, because lvalue has identity

example(30); // Does not compile because 30 is an rvalue
             // rvalues do not have identity
```

But, why is it when an lvalueFilter is defined as an `int&`, it allows only lvalues? Surprisingly, the reason is not that the compiler will deconstruct the rvalue once the line ends - the compiler can avoid doing that.

The reason has to do with an rvalue being known only by an lvalue. Since it's lifetime is supposed to end once the line ends, writing to the rvalue should be impossible. 

That's the reason int& can't bind to an rvalue - it allows write. 

But it is still possible to reference an rvalue, adding `const` disables write, leaving only read, so `const int&` can bind to an rvalue.

```
void example(const int& anyValue);

int lvalue;
example(lvalue); // Compiles, because lvalue has identity

example(30); // Compiles, because const enables only read
```

The value system was left untouched for another decade, until C++11 optimized assigning data by adding a new way of doing it.

To explain how the new method works, let's first look at how memory is structured. 

When you define a variable, space is allocated in memory to accommodate that variable. The variable owns the allocated space

```
int var1; // Memory: | var1[4 bytes] |
int var2; // Memory: | var1[4 bytes] | var2[4 bytes] |

The typical approach for inheriting data is copying the bytes

int original = 1 ; // Memory: | original[1] | 
int copied = original; // Memory: | original[1] | copied[1] |
```

C++11's new approach instead moves the ownership:
1. moves the ownership from the original to the moved variable
2. sets the original ownership to null
    - original has not been deconstructed - it still points to a memory location
    - but because it's null, where it points to is not set, meaning its data is essentially random.

```
int original = 1 ; // Memory: | original[1] |
int moved = std::move(original); // Memory: | moved[1] | original[null] |
```

This approach is faster than copying for larger objects, at the downside of leaving the original variable data to be random. 

For this reason, lvalues can't be moved by default, because the compiler assumes it'll still be used, so it protects the data.

If `std::move(original)`can't be an lvalue, what value is it? It can't be an rvalue either because it has identity - it's referring to a stable place in memory.

To answer this question, C++11 added the xvalue. Having a type of `<type>&&`, the xvalue - short for expiring value - is an lvalue that explicitly gives permission to be moved. The value of `std::move(original)` is xvalue. 

`original` will be set to null after `std::move`, so once `std::move(original)` is called, `original` should not be used.

Six years later, C++17 optimized lvalue initialization by changing how it treats rvalues.

Before this change, C++ treated an rvalue as an object, meaning it took up space.

```
int a = 30 + 10; // Memory: | a[4 bytes] | (30+10)[4 bytes] |
```

C++17 changed it so that if it can, only lvalues are treated as an object, and the rvalue is just used as an instruction to initialize the lvalue.

```
int a = 30 + 10; // Memory: | a[(30+10)] |
```

Not only did this optimization reduced memory spikes, it also reduced the time required to initialize an lvalue by not having to construct, move and destruct an rvalue.