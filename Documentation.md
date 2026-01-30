# Documentation
Welcome to the Documentation for the Advanced Template

## Advanced Controller
### Initalization

```cpp
atd::Controller::Controller()
```

Brief: Creates a new Controller object.

Example:
```cpp
atd::Controller Controller1();
```

***


```cpp
adt::Controller::Controller(vex::controllerType type)
```

Brief: Creates a new Controller object.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| type    | The type of controller being created. This can be set to primary or partner. |

Example:
```cpp
atd::Controller Controller1(vex::controllerType::primary);
```


***


### printAt
```cpp
void adt::Controller::printAt(int row, int col, const char* format, ...)
```
Parameters:
| Name    | Explanation |
| -------- | ------- |
| row    | The row to print on |
| col    | The column to print on |
| format    | The text to print |
| ...    | Additonal Arguements |

Example:
``` cpp
atd::Controller Controller1();

int main(){
  Controller1.printAt(1, 1, "Hello, VEX!");
}
```

## Advanced Thread
Threads are used to run functions asynchronously. While ```vex::thread``` works fine in basic cases, Advanced Thread has more advanced capabilities, such as allowing for lambda functions.
### Initalization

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
atd::Thread::Thread( int  (* callback)(void) )
```

Brief: Creates a new Thread.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| callback | The referenced function to run async. Must be C-Style |

Example:
```cpp
int foo1(){
  while (true) {
    Controller1.Screen.clearScreen();
    Controller1.printAt(1, 1, "Hello World");
    wait(1, second);
  }
  return 0;
}

void function(){
  atd::Thread Thread1(foo1);
}
```

***

```cpp
atd::Thread::Thread( int  (* callback)(void *), void *arg )
```

Brief: Creates a new Thread.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| callback | The referenced function to run async. Must be C-Style |
| arg | Pointer to the arguments to pass to the function |

Example:
```cpp
int foo1(std::string text){
  while (true) {
    Controller1.Screen.clearScreen();
    Controller1.printAt(1, 1, "%s", text.c_str());
    wait(1, second);
  }
  return 0;
}

void function(){
  atd::Thread Thread1(foo1, "Hello World");
}
```

***

