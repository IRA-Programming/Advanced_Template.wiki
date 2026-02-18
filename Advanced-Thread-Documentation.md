# Advanced Thread
Threads are used to run functions asynchronously. While ```vex::thread``` works fine in basic cases, Advanced Thread has more advanced capabilities, such as allowing for lambda functions. However, it is important to note that this formats into a ```vex::thread``` and in reality, the ```vex::thread``` is actually doing the work.
## Initalization

```cpp
atd::Thread::Thread()
```
Brief: Creates a new Thread.

Example:
```cpp
atd::Thread Thread1();
```

***

```cpp
atd::Thread::Thread( int  (* callback)(void *), void *arg )
```

Brief: Creates a new Thread.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| callback | The referenced function to run async. Must be C-Style and return `int`|
| arg | Pointer to the arguments to pass to the function |

Example:
```cpp
int foo1(void* arg){
  std::string* textPtr = static_cast<std::string*>(arg);
  std::string text = *textPtr;

  delete textPtr;
  for (int i = 0; i < 5; i++) {
    Controller1.Screen.clearScreen();
    Controller1.printAt(1, 1, "%s", text.c_str());
    wait(1, second);
  }
  return 0;
}

void function(){
  void* myText = new std::string("Hello World");
  atd::Thread Thread1(foo1, myText);
}
```

***

```cpp
atd::Thread::Thread( void (* callback)(void *), void *arg )
```

Brief: Creates a new Thread.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| callback | The referenced function to run async. Must be C-Style and return `void`|
| arg | Pointer to the arguments to pass to the function |

Example:
```cpp
void foo1(void* arg){
  std::string* textPtr = static_cast<std::string*>(arg);
  std::string text = *textPtr;

  delete textPtr;
  for (int i = 0; i < 5; i++) {
    Controller1.Screen.clearScreen();
    Controller1.printAt(1, 1, "%s", text.c_str());
    wait(1, second);
  }
}

void function(){
  void* myText = new std::string("Hello World");
  atd::Thread Thread1(foo1, myText);
}
```

***

```cpp
atd::Thread::Thread(std::function<void()> func)
```

Brief: Creates a new Thread.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| callback | The referenced function to run async. This allows for lambda functions to be added.|

Example:
```cpp
void function(){
  std::vector<std::string> myTexts = {"Hello", "Hi", "Goodbye", "Bye"};
  atd::Thread Thread1([&](){
    for (const std::string &text : myTexts){
      Controller1.Screen.clearScreen();
      Controller1.printAt(1, 1, "%s", text.c_str());
      wait(2, second);
    }
  });
}
```