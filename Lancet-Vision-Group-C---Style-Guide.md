# Lancet Vision Group C++ Style Guide

## Project Structure

### File Name

A C++ source code file should end with `.cpp` and a header file should end with `.hpp`. In general, every `.cpp` file should have an associated `.hpp` file and the associated `.hpp` file should be in the same folder with the `.cpp` file. There are some common exceptions, such as unit tests and the `Main.cpp` file which contains only the `main(int, const char**)` function. 



### File Structure

```
<Project-Root>
 ├── CMakeList.txt
 ├── README.md
 ├── Assets
 │    └── ...
 ├── Documents
 │    └── ...
 ├── Scripts
 │    └── ...
 ├── Source
 │    ├── Main.cpp
 │    ├── Config.h
 |    ├── Common
 │    |    ├── Common.hpp
 │    |    └── ...
 │    ├── <Other-Modules>
 │    |    ├── ...
 │    |    ├── Sample.cpp
 │    |    └── Sample.hpp
 │    └──  ...
 └── ThirdParty
      └── ...
```



## Header Files

All header files should have `#pragma once` guards on the top to prevent multiple inclusion. 

### Including Order

Follow the order when including header files to avoid conflict or other issues: Headers in your project first, framework headers second, third-party library headers third, standard libraries next, and system libraries last, for example:

```cpp
#include "MyModule/MyHeader.hpp"

// framework headers
#include <QApplication>
#include <QDataStream>
#include <QEventLoop>

// third party libraries
#include <opencv2/opencv.hpp>

// leave a blank line here between headers from different libraries
#include <boost/beast/core.hpp>
#include <boost/asio.hpp>
#include <boost/asio/ssl.hpp>

// C/C++ standard libraries
#include <iostream>
#include <cstdlib>

// system libraries
#include <unistd.h>
#include <syscall.h>
#include <linux/sysctl.h>
```



## Naming

| Identifier Type                                              | Naming Style       |
| ------------------------------------------------------------ | ------------------ |
| `class` / `struct` / `enum` / `enumerators` / `type alias` / `typename parameter` | `PascalCase`       |
| `variable` / `field` / `function` / `method`                 | `camelCase`        |
| `macros` / `const variable` / `const template parameter`     | `UPPER_SNAKE_CASE` |

For the purposes of the naming rules below, a "word" is anything that you would write in English without internal spaces. This includes abbreviations, such as acronyms and initialisms. For names written in mixed case (also sometimes referred to as "[Camel case](https://en.wikipedia.org/wiki/Camel_case)" or "[Pascal case](https://en.wiktionary.org/wiki/Pascal_case)"), in which the first letter of each word is capitalized, prefer to capitalize abbreviations as single words, e.g., `startHttpServer()` rather than `startHTTPServer()`.



## Code Formatting

### Line Length

In general, each line of text in your code should be at most 120 characters long.

A line may exceed 120 characters if it is

- a comment line which is not feasible to split without harming  readability, ease of cut and paste or auto-linking -- e.g., if a line  contains an example command or a literal URL longer than 120 characters.

- a string literal that cannot easily be wrapped at 120 columns.  This may be because it contains URIs or other semantically-critical pieces,  or because the literal contains an embedded language, or a multiline  literal whose newlines are significant like help messages.  In these cases, breaking up the literal would  reduce readability, searchability, ability to click links, etc. Except for  test code, such literals should appear at namespace scope near the top of a file. If a tool like Clang-Format doesn't recognize the unsplittable content,  [disable the tool](https://clang.llvm.org/docs/ClangFormatStyleOptions.html#disabling-formatting-on-a-piece-of-code) around the content as necessary.  

  (We must balance between usability/searchability of such literals and the  readability of the code around them.)  

- an include statement

- a using-declaration




### Conditionals

In an `if` statement, including its optional `else if` and `else` clauses, put one space between the `if` and the opening parenthesis, and between the closing parenthesis and the curly brace (if any), but no spaces between the parentheses and the condition or initializer. If the optional initializer is present, put a space or newline after the semicolon, but not before.

```cpp
if(condition) {             // Bad - space missing after `if`
if ( condition ) {          // Bad - space between the parentheses and the condition
if (condition){             // Bad - space missing before {
if(condition){              // Doubly bad
if (int a = f();a == 10) {  // Bad - space missing after the semicolon
```

Always use curly braces for the controlled statements following `if`, `else if` and `else`. Break the line immediately after the opening brace, and immediately before the closing brace. A subsequent `else`, if any, appears on the same line as the preceding closing brace, separated by a space.

There should always be a line break after each if-statement except the if-statement is the last statement of a code block.

```cpp
// Good
if (condition) {   // no spaces inside parentheses, space before brace
    doOneThing();  // 4 spaces indent
    doAnotherThing();
} else if (int bar = foo(); bar != 3) {  // closing brace on new line, else on same line
    doAThirdThing(bar);
} else {
    doNothing();
}

// Bad - One Line
if (condition) { doSomething(); }

// Bad - No Braces
if (condition)
    doSomething();

// Doubly bad
if (condition) doSomething();
```



### Loops

Braces are essential for single-statement loops.

```cpp
// Good
for (int i = 0; i < numLoops) {
    doSomething(i);
}

// Bad - No Braces
for (int i = 0; i < numLoops)
    doSomething(i);
```

Empty loop bodies should use either an empty pair of braces or `continue` with no braces, rather than a single semicolon.

```cpp
while (condition) {
  // Repeat test until it returns false.
}

for (int i = 0; i < numLoops; ++i) {}  // Good - one newline is also OK.
while (condition) continue;            // Good - continue indicates no logic.
while (condition);                     // Bad - looks like part of do-while loop.
```



### Switch Statements

Switch statements should always use braces for blocks except empty case body and there should be always be a `break;` after each case body. 

There should always be a line break after each case-break block.

Never use fall-through in switch-case statement.

```cpp
switch (item) {
    case exampleCase0: {
        ...
    } break;
    
    case exampleCase1: {
        ...
    } break;
    
    case exampleCase2: break;
    
    default: break;
}
```



### Boolean Expressions

When you have a boolean expression that is longer than the [standard line length](https://drake.mit.edu/styleguide/cppguide.html#Line_Length), be consistent in how you break up the lines.

```cpp
if (
    thisOneThing > thisOtherThing &&
    aThirdThing == aFourthThing &&
    yetAnother && lastOne
) {
    doSomething();
    ...
}
```

Or use a temporary boolean variable to store the result of the expression:

```cpp
bool condition = (
    thisOneThing > thisOtherThing && 
    aThirdThing == aFourthThing && 
    yetAnother && lastOne
);

if (condition) {
    doSomething();
    ...
}
```


Note that when the code wraps in this example. Feel free to insert extra parentheses judiciously because they can be very helpful in increasing readability when used appropriately, but be careful about overuse. Also note that you should always use the punctuation operators, such as `&&` and `~`, rather than the word operators, such as `and` and `compl`.



### Return Values

```cpp
return result;  // No parentheses in the simple case.

// Parentheses OK to make a complex expression more readable.
return (
    someReallyLoooooooongCondition && 
    anotherReallyLoooooooongCondition
);
```



### Function Declarations and Definitions

Return type on the same line as function name, parameters on the same line if they fit. Wrap parameter lists which do not fit on a single line as you would wrap arguments in a function call. 

Functions look like this:

```cpp
ReturnType ClassName::functionName(Type param0, Type param1) {
    doSomething();
    ...
}
```

If you have too much text to fit on one line:

```cpp
ReturnType ClassName::ReallyLongFunctionName(
    Type param0, Type param1, Type param2, 
    Type param3, Type param4, Type param5) 
{
    DoSomething();
    ...
}
```

Some points to note:

- Choose good parameter names.
- If you cannot fit the return type and the function name on a single line, break between them.
- If you break after the return type of a function declaration or definition, do not indent.
- The open parenthesis is always on the same line as the function name.
- There is never a space between the function name and the open parenthesis.
- There is never a space between the parentheses and the parameters.
- The open curly brace is always on the start of the next line.
- The close curly brace is either on the last line by itself or on the same line as the open curly brace.
- There should be a space between the close parenthesis and the open curly brace.
- All parameters should be aligned if possible.
- Wrapped parameters have a 4 space indent.



### Lambda Expressions

Format parameters and bodies as for any other function, and capture lists like other comma-separated lists.

For by-reference captures, do not leave a space between the ampersand (&) and the variable name.

```
int x = 0;
auto xPlus = [&x](int n) -> int { return x + n; }
```

Short lambdas may be written inline as function arguments.

```cpp
std::set<int> toRemove = {7, 8, 9};
std::vector<int> digits = {3, 9, 1, 8, 4, 7, 1};
digits.erase(std::remove_if(digits.begin(), digits.end(), [&toRemove](int i) {
    return toRemove.find(i) != toRemove.end();
}), digits.end());
```



### Function Calls

Either write the call all on a single line or start the arguments on a new line indented by four spaces and continue at that 4 space indent. In the absence of other considerations, use the minimum number of lines, including placing multiple arguments on each line where appropriate.

Function calls have the following format:

```cpp
bool result = doSomething(argument0, argument1, argument2);
```

If the arguments do not all fit on one line, they should be broken up onto multiple lines:

```cpp
bool result = doSomething(
    argument0, argument1, argument2, 
    argument3, argument4, argument5
);
```

Put multiple arguments on a single line to reduce the number of lines necessary for calling a function unless there is a specific readability problem. Some find that formatting with strictly one argument on each line is more readable and simplifies editing of the arguments. However, we prioritize for the reader over the ease of editing arguments, and most readability problems are better addressed with the following techniques.

If having multiple arguments in a single line decreases readability due to the complexity or confusing nature of the expressions that make up some arguments, try creating variables that capture those arguments in a descriptive name:

```cpp
int myHeuristic = scores[x] * y + bases[x];
bool result = DoSomething(myHeuristic, x, y, z);
```

If there is still a case where one argument is significantly more readable on its own line, then put it on its own line. The decision should be specific to the argument which is made more readable rather than a general policy.

Sometimes arguments form a structure that is important for readability. In those cases, feel free to format the arguments according to that structure:

```cpp
// Transform the widget by a 3x3 matrix.
myWidget.Transform(
    x1, x2, x3,
    y1, y2, y3,
    z1, z2, z3
);
```



### Variable and Array Initialization

Always use `=` if the `=` is not overloaded. You can choose to use `=` if `=` implicitly calls the constructor in some situation:

```
const int x = 1;
float scale = 2;
std::string name = "Alice";
```

You can also call the constructor explicitly:

```
std::string name("Alice");
```

Use `{}` to initialize a variable only when:

- it is a **struct** and does not have suitable constructor
- it is a class or struct which has a constructor accepts a `std::initializer_list`:

```cpp
struct Vector3f
{
    float x, y, z;
}

Vector3f vec = { 1.0, 2.0, 3.0 };
std::vector<float> stdvec = { 1.0, 2.0, 3.0 }
```

Here is another example:

```cpp
class BoxedInt
{
  private:
    int value;
  public:
    BoxedInt(int val) : value(val) {}
};

BoxedInt x(1);     // Good - calls the constructor explicitly
BoxedInt y = 1;    // Okay - `=` calls the constructor implicitly
BoxedInt z { 1 };  // Bad  - `BoxedInt` is a class, not a struct
```



### Braced Initializer List Format

Format a braced initializer list in a Json-like style.

```cpp
// Examples of braced init list on a single line.
return { foo, bar };
functionCall({ foo, bar });
std::pair<int, int> myPair { foo, bar };

// When you have to wrap.
SomeFunction(
    { "assume a zero-length name before {" },
    someOtherFunctionParameter
);

SomeType variable
{
    some, other, values,
    { "assume a zero-length name before {" },
    SomeOtherType
    {
        "Very long string requiring the surrounding breaks.",
        some, other, values
    },
    SomeOtherType
    {
        "Slightly shorter string",
        some, other, values
    }
};

SomeType someReallyLooooongVariableName { 
    "This is tooooooooooooo long to fit all in one line"
};

MyType m = {  // Here, you could also break before {.
    someReallyLooooooongVariableName0,
    someReallyLooooooongVariableName1,
    { short, interior, list },
    {
        interiorwrappinglist1,
        interiorwrappinglist2
    }
};
```



### Classes and Structs

Any base class name should be on the same line as  the subclass name, subject to the 120-column limit.

Structs should not have `protected` or `private` section.

All methods in a struct should be inline method.

The `public:`, `protected:`,  and `private:` keywords should be indented 2 spaces.

Inner classes should be declared before fields, fields should be declared before method.

The `public` section should be first,  followed by the `protected` and finally the  `private` section.

Do not drop out the first `private:` keyword.

```cpp
class MyClass : public OtherClass 
{
  private:  // Note the 2 space indent!
    
    struct InnerStruct
    {
        int intField;
        float floatField;
        inline void addToInt(int val) { intField + val; }
    };
    
  private:
    
    int someVar;  // Regular 4 space indent.
    int someOtherVar;
    
  public:
    
    MyClass();
    explicit MyClass(int var);
    ~MyClass() {}

    void SomeFunction();
    void SomeFunctionThatDoesNothing() {}

    inline void setSomeVar(int var) { someVar = var; }
    inline int getSomeVar() const { return SomeVar; }
    
  protected:
    
    virtual void someVirtualFunction() = 0;
    void someOverrideFunction() override;

  private:
    
    bool someInternalFunction();
    
};
```



## Other Rules

### Never use `using namespace std`

It will make your own namespace dirty, DO NOT use!



### Use `nullptr` instead of `NULL`

Never use `NULL` in modern C++ code.



### Use `enum class` instead of `enum`

```cpp
enum class Color { Black, White, Red }
auto c = Color::White;  // Correct
Color c = White;  // Compile error
```



### Use `using` instead of `typedef`

```cpp
using NodePtr = std::shared_ptr<Node>;  // Good
typedef std::shared_ptr<Node> NodePtr;  // Bad
```



### Use `delete` to declare a deleted function instead of declare it in `private` section

```c++
// Bad
class Example
{
  private:
    Example();
}

// Good
class Example
{
  public:
    Example() = delete;
}
```



### Use `auto` when explicit types are repetitive and redundant or the type is not important

```c++
auto* myExample = new MyExample();  // Good
MyExample* myExample = new MyExample();  // Bad - redundant
```

```cpp
// Good
for (auto iter = vec.begin(); iter; iter != vec.end()) { ... }

// Bad
for (std::vector<int>::iterator iter = vec.begin(); iter; iter != vec.end()) { ... }
```



## Code Example: `AvlTreeMap.hpp`

*Due to space limitations, the following code has been partially truncated, visit [OI-Wiki](https://oi-wiki.org/ds/avl) if you want to see the full source code.*

```cpp
/**
 * @file AvlTreeMap.hpp
 * @brief An AVLTree-based map implementation
 * @details The map is sorted according to the natural ordering of its
 *  keys or by a {@code Compare} function provided; This implementation
 *  provides guaranteed log(n) time cost for the contains, get, insert
 *  and remove operations.
 * @author [r.ivance](https://github.com/RIvance)
 */

#ifndef AVLTREE_MAP_HPP
#define AVLTREE_MAP_HPP

#include <cstdint>
#include <cstddef>
#include <cassert>
#include <memory>
#include <functional>
#include <utility>
#include <stack>
#include <vector>

/**
 * An AVLTree-based map implementation
 * https://en.wikipedia.org/wiki/AVL_tree
 * @tparam Key the type of keys maintained by this map
 * @tparam Value the type of mapped values
 * @tparam Compare
 */
template <
    typename Key, typename Value,
    typename Compare = std::less<Key>
>
class AvlTreeMap
{
  private:

    using USize = size_t;
    using Factor = int64_t;

    Compare compare = Compare();

  public:

    struct Entry
    {
        Key key;
        Value value;

        bool operator==(const Entry & rhs) const noexcept
        {
            return this->key == rhs.key && this->value == rhs.value;
        }

        bool operator!=(const Entry & rhs) const noexcept
        {
            return this->key != rhs.key || this->value != rhs.value;
        }
    };

  private:

    struct Node
    {
        using Ptr = std::shared_ptr<Node>;
        using Provider = const std::function<Ptr(void)> &;
        using Consumer = const std::function<void(const Ptr &)> &;

        Key key;
        Value value {};

        Ptr left = nullptr;
        Ptr right = nullptr;

        USize height = 1;

        explicit Node(Key k) : key(std::move(k)) {}
        explicit Node(Key k, Value v) : key(std::move(k)), value(std::move(v)) {}

        ~Node() = default;

        inline bool isLeaf() const noexcept
        {
            return this->left == nullptr && this->right == nullptr;
        }

        inline void updateHeight() noexcept
        {
            if (this->isLeaf()) {
                this->height = 1;
            } else if (this->left == nullptr) {
                this->height = this->right->height + 1;
            } else if (this->right == nullptr) {
                this->height = this->left->height + 1;
            } else {
                this->height = std::max(left->height, right->height) + 1;
            }
        }

        inline Factor factor() const noexcept
        {
            if (this->isLeaf()) {
                return 0;
            } else if (this->left == nullptr) {
                return (Factor) this->right->height;
            } else if (this->right == nullptr) {
                return (Factor) -this->left->height;
            } else {
                return (Factor) (this->right->height - this->left->height);
            }
        }

        inline Entry entry() const
        {
            return Entry { key, value };
        }

        static Ptr from(const Key & k)
        {
            return std::make_shared<Node>(Node(k));
        }

        static Ptr from(const Key & k, const Value & v)
        {
            return std::make_shared<Node>(Node(k, v));
        }
    };

    using NodePtr = typename Node::Ptr;
    using ConstNodePtr = const NodePtr&;
    using NodeProvider = typename Node::Provider;
    using NodeConsumer = typename Node::Consumer;

    NodePtr root = nullptr;
    USize count = 0;

    using K = const Key&;
    using V = const Value&;

  public:

    using EntryList = std::vector<Entry>;
    using KeyValueConsumer = const std::function<void(K, V)> &;
    using MutKeyValueConsumer = const std::function<void(K, Value &)> &;
    using KeyValueFilter = const std::function<bool(K, V)> &;

    class NoSuchMappingException : protected std::exception
    {
      private:

        const char* message;

      public:

        explicit NoSuchMappingException(const char* msg) : message(msg) {}
        const char* what() const noexcept override { return message; }
    };

    AvlTreeMap() noexcept = default;

    /**
     * Returns the number of entries in this map.
     * @return size_t
     */
    inline USize size() const noexcept
    {
        return this->count;
    }

    /**
     * Returns true if this collection contains no elements.
     * @return bool
     */
    inline bool empty() const noexcept
    {
        return this->count == 0;
    }

    /**
     * Removes all of the elements from this map.
     */
    void clear() noexcept
    {
        this->root = nullptr;
        this->count = 0;
    }

    /**
     * Returns the value to which the specified key is mapped; If this map
     * contains no mapping for the key, a {@code NoSuchMappingException} will
     * be thrown.
     * @param key
     * @return AvlTreeMap<Key, Value>::Value
     * @throws NoSuchMappingException
     */
    Value get(K key) const
    {
        if (this->root == nullptr) {
            throw NoSuchMappingException("Invalid key");
        } else {
            NodePtr node = this->getNode(this->root, key);
            if (node != nullptr) {
                return node->value;
            } else {
                throw NoSuchMappingException("Invalid key");
            }
        }
    }

    /**
     * Returns the value to which the specified key is mapped; If this map
     * contains no mapping for the key, a new mapping with a default value
     * will be inserted.
     * @param key
     * @return AvlTreeMap<Key, Value>::Value &
     */
    Value & getOrDefault(K key)
    {
        if (this->root == nullptr) {
            this->root = Node::from(key);
            this->count += 1;
            return this->root->value;
        } else {
            return this->getNodeOrProvide(this->root, key, [&key]() {
                return Node::from(key);
            })->value;
        }
    }

    /**
     * Returns true if this map contains a mapping for the specified key.
     * @param key
     * @return bool
     */
    bool contains(K key) const
    {
        return this->getNode(this->root, key) != nullptr;
    }

    /**
     * Associates the specified value with the specified key in this map.
     * @param key
     * @param value
     */
    void insert(K key, V value)
    {
        if (this->root == nullptr) {
            this->root = Node::from(key, value);
            this->count += 1;
        } else {
            this->insert(this->root, key, value);
        }
    }

    /**
     * If the specified key is not already associated with a value, associates
     * it with the given value and returns true, else returns false.
     * @param key
     * @param value
     * @return bool
     */
    bool insertIfAbsent(K key, V value)
    {
        USize sizeBeforeInsertion = this->size();
        if (this->root == nullptr) {
            this->root = Node::from(key, value);
            this->count += 1;
        } else {
            this->insert(this->root, key, value, false);
        }
        return this->size() > sizeBeforeInsertion;
    }

    /**
     * If the specified key is not already associated with a value, associates
     * it with the given value and returns the value, else returns the associated
     * value.
     * @param key
     * @param value
     * @return AvlTreeMap<Key, Value>::Value &
     */
    Value & getOrInsert(K key, V value)
    {
        if (this->root == nullptr) {
            this->root = Node::from(key, value);
            this->count += 1;
            return root->value;
        } else {
            NodePtr node = getNodeOrProvide(this->root, key, [&]() {
                return Node::from(key, value);
            });
            return node->value;
        }
    }

    Value operator[](K key) const
    {
        return this->get(key);
    }

    Value & operator[](K key)
    {
        return this->getOrDefault(key);
    }

    /**
     * Removes the mapping for a key from this map if it is present;
     * Returns true if the mapping is present else returns false
     * @param key the key of the mapping
     * @return bool
     */
    bool remove(K key)
    {
        if (this->root == nullptr) {
            return false;
        } else {
            return this->remove(this->root, key, [](ConstNodePtr) {});
        }
    }

    /**
     * Removes the mapping for a key from this map if it is present and returns the
     * value which is mapped to the key; If this map contains no mapping for the key,
     * a {@code NoSuchMappingException} will be thrown.
     * @param key
     * @return AvlTreeMap<Key, Value>::Value
     * @throws NoSuchMappingException
     */
    Value getAndRemove(K key)
    {
        Value result;
        NodeConsumer action = [&](ConstNodePtr node) {
            result = node->value;
        };

        if (root == nullptr) {
            throw NoSuchMappingException("Invalid key");
        } else {
            if (remove(this->root, key, action)) {
                return result;
            } else {
                throw NoSuchMappingException("Invalid key");
            }
        }
    }

    /**
     * Performs the given action for each key and value entry in this map.
     * The value is mutable for the action.
     * @param action
     */
    void forEachMut(MutKeyValueConsumer action)
    {
        this->inorderTraversal([&](ConstNodePtr node) {
            action(node->key, node->value);
        });
    }

    /**
     * Returns a list containing all of the entries in this map.
     * @return AvlTreeMap<Key, Value>::EntryList
     */
    EntryList toEntryList() const
    {
        EntryList entryList;
        this->inorderTraversal([&](ConstNodePtr node) {
            entryList.push_back(node->entry());
        });
        return entryList;
    }

  private:

    static NodePtr rotateLeft(ConstNodePtr node)
    {
        NodePtr successor = node->right;
        node->right = successor->left;
        successor->left = node;

        node->updateHeight();
        successor->updateHeight();

        return successor;
    }

    static NodePtr rotateRight(ConstNodePtr node)
    {
        NodePtr successor = node->left;
        node->left = successor->right;
        successor->right = node;

        node->updateHeight();
        successor->updateHeight();

        return successor;
    }

    static void swapNode(NodePtr & lhs, NodePtr & rhs)
    {
        std::swap(lhs->key, rhs->key);
        std::swap(lhs->value, rhs->value);
        std::swap(lhs, rhs);
    }

    static void fixBalance(NodePtr & node)
    {
        if (node->factor() < -1) {
            if (node->left->factor() < 0) {
                //  Left-Left Case
                node = rotateRight(node);
            } else {
                //  Left-Right Case
                node->left = rotateLeft(node->left);
                node = rotateRight(node);
            }
        } else if (node->factor() > 1) {
            if (node->right->factor() > 0) {
                //  Right-Right Case
                node = rotateLeft(node);
            } else {
                //  Right-Left Case
                node->right = rotateRight(node->right);
                node = rotateLeft(node);
            }
        }
    }

    NodePtr getNodeOrProvide(NodePtr & node, K key, NodeProvider provide)
    {
        assert(node != nullptr);

        if (key == node->key) {
            return node;
        }

        assert(key != node->key);

        NodePtr result;

        if (compare(key, node->key)) {
            /* key < node->key */
            if (node->left == nullptr) {
                result = node->left = provide();
                this->count += 1;
                node->updateHeight();
            } else {
                result = getNodeOrProvide(node->left, key, provide);
                node->updateHeight();
                fixBalance(node);
            }
        } else {
            /* key > node->key */
            if (node->right == nullptr) {
                result = node->right = provide();
                this->count += 1;
                node->updateHeight();
            } else {
                result = getNodeOrProvide(node->right, key, provide);
                node->updateHeight();
                fixBalance(node);
            }
        }

        return result;
    }

    NodePtr getNode(ConstNodePtr node, K key) const
    {
        assert(node != nullptr);

        if (key == node->key) {
            return node;
        }

        if (compare(key, node->key)) {
            /* key < node->key */
            return node->left == nullptr ? nullptr : getNode(node->left, key);
        } else {
            /* key > node->key */
            return node->right == nullptr ? nullptr : getNode(node->right, key);
        }
    }

    void insert(NodePtr & node, K key, V value, bool replace = true)
    {
        assert(node != nullptr);

        if (key == node->key) {
            if (replace) {
                node->value = value;
            }
            return;
        }

        assert(key != node->key);

        if (compare(key, node->key)) {
            /* key < node->key */
            if (node->left == nullptr) {
                node->left = Node::from(key, value);
                this->count += 1;
                node->updateHeight();
            } else {
                insert(node->left, key, value, replace);
                node->updateHeight();
                fixBalance(node);
            }
        } else {
            /* key > node->key */
            if (node->right == nullptr) {
                node->right = Node::from(key, value);
                this->count += 1;
                node->updateHeight();
            } else {
                insert(node->right, key, value, replace);
                node->updateHeight();
                fixBalance(node);
            }
        }
    }

    bool remove(NodePtr & node, K key, NodeConsumer action)
    {
        assert(node != nullptr);

        if (key != node->key) {
            if (compare(key, node->key)) {
                /* key < node->key */
                NodePtr & left = node->left;
                if (left != nullptr && remove(left, key, action)) {
                    node->updateHeight();
                    fixBalance(node);
                    return true;
                } else {
                    return false;
                }
            } else {
                /* key > node->key */
                NodePtr & right = node->right;
                if (right != nullptr && remove(right, key, action)) {
                    node->updateHeight();
                    fixBalance(node);
                    return true;
                } else {
                    return false;
                }
            }
        }

        assert(key == node->key);
        action(node);

        if (node->isLeaf()) {
            // Case 1: no child
            node = nullptr;
        } else if (node->right == nullptr) {
            // Case 2: left child only
            node = node->left;
            node->updateHeight();
        } else if (node->left == nullptr) {
            // Case 3: right child only
            node = node->right;
            node->updateHeight();
        } else if (node->right->left == nullptr) {
            // Case 4: both left and right child, right child has no left child
            NodePtr right = node->right;
            swapNode(node, right);
            right->right = node->right;
            node = right;
            node->updateHeight();
            fixBalance(node);
        } else {
            // Case 5: both left and right child, right child is not a leaf
            // Step 1. find the node N with the smallest key
            //         and its parent P on the right subtree
            NodePtr successor = node->right;
            NodePtr parent = node;
            while (successor->left != nullptr) {
                parent = successor;
                successor = parent->left;
            }
            // Step 2. swap S and N
            swapNode(node, successor);
            // Step 3. remove node N like Case 1 or Case 3
            parent->left = node->right;
            // Restore node
            node = successor;
            // Step 4. update height for P
            parent->updateHeight();
        }

        this->count -= 1;
        return true;
    }

    void inorderTraversal(NodeConsumer action) const
    {
        if (this->root == nullptr) {
            return;
        }

        std::stack<NodePtr> stack;
        NodePtr node = this->root;

        while (node != nullptr || !stack.empty()) {
            while (node != nullptr) {
                stack.push(node);
                node = node->left;
            }
            if (!stack.empty()) {
                node = stack.top();
                stack.pop();
                action(node);
                node = node->right;
            }
        }
    }
};

#endif // AVLTREE_MAP_HPP
```

