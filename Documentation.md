# Documentation
Welcome to the Documentation for the Advanced Template

## Advanced Controller
**Initalization:**

```atd::Controller::Controller()```

Brief: Creates a new Controller object.

Example:
```
atd::Controller Controller1();
```

```adt::Controller::Controller(vex::controllerType type)```

Brief: Creates a new Controller object.

Parameters:
| Name    | Explanation |
| -------- | ------- |
| type    | The type of controller being created. This can be set to primary or partner. |

Example:
```
atd::Controller Controller1(vex::controllerType::primary);
```