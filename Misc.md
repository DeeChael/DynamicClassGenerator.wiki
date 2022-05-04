# Var
There are many static methods in Var class to create and get a var.\
```java
Var.objectsField(Var, String);
/*
 * var.string;
 */

Var.staticField(Class<?>, String);
/*
 * className.string
 */

Var.castObject(Var, Class<?> | JClass | JInterface | JEnum);
/*
 * ((className) var)
 */

Var.invokeMethod(Var, String, Var...)
/*
 * var.string(var...);
 */

Var.invokeMethod(Class<?> | JClass | JInterface | JEnum, String, Var...)
/*
 * className.string(var...);
 */

Var.invokeThisMethod(String, Var...)
/*
 * this.string(var...);
 */

Var.invokeSuperMethod(String, Var...)
/*
 * super.string(var...);
 */

Var.constructor(Class<?> | JClass | JInterface | JEnum, Var...)
/*
 * new className(var...);
 */

Var.initializedArray(Class<?> | JClass | JInterface | JEnum, int)
/*
 * new className[int];
 */

Var.initializedArray(Class<?> | JClass | JInterface | JEnum, Var...)
/*
 * new className[] {var...};
 */

// The rest of the methods, you can understand by its name (It's not because I'm lazy to write them)

```

# Requirement
WIP

# Creator
## IfElseCreator
WIP
## Try-Catch
### TryCatchCreator
WIP
### TryCatcherInnerCreator
WIP
## SwitchCaseCreator
WIP

# JAnonymousClass
WIP

# JField
WIP

# JStringVar
WIP

# JGenerator
WIP