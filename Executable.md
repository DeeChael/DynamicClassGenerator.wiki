# JExecutable
There are many methods in JExecutable, let me introduce them!
## Create Variable
It's easy to understand, to create a local variable in the executable structure like 
```java
VariableType variableName = ...;
```
To add this operation:
```java
executable.createVar(Class<?>, String, Var)
```
1.Class<?>, is the type of the variable.\
2.String, is the name of the variable, will be added 'jvar_' prefix automatically.\
3.Var, the content of the var, to get a var please see Var in Misc Category
Example: 
```java
executable.createVar(String.class, "string", JStringVar.stringVar("Example"));
```
Generated code: 
```java
java.lang.String jvar_string = "Example";
```

Additionally, if the type of the variable which you want to create has types like List<>, please invoke this method:
```java
executable.createTypeVar(Class<?>, Class<?>[], String, Var);
```
The second parameter is the type element.\
Example: 
```java
executable.createTypeVar(List.class, new Class<?>[] {String.class}, "list", Var.constructor(ArrayList.class));
```
Generated code: 
```java
java.util.List<String> jvar_list = new java.util.ArrayList<>();
```

Return a Var (ReferringVar or ReferringVar4JGeneratable)

## Re-set the value of the variable
Only supports JField, FieldVar and ReferringVar(ReferringVar4JGeneratable)\
Usage: 
```java
executable.resetVar(Supported Var, Var)
```
The second var is the value, it's nullable. If null, it'll be set to null.\
Example:
```java
Var stringVar = executable.createVar(String.class, "string", JStringVar.stringVar("Example"));
executable.resetVar(stringVar, JStringVar.stringVar("Reset"));
```
Generated code:
```java
java.lang.String jvar_string = "Example";
jvar_string = "Reset";
```

## Add a label
It's used for loop\
```java
executable.createLabel(String);
```
String is the name of the label\
Example: 
```java
executable.createLabel("AAAA");
```
Generated code:
```java
AAAA:
```

## Invoke a method
The most important part

There are five types of invoking method

(1) Invoke a method of a variable\
```java
executable.invokeMethod(Var, String, Var...);
```
1.Var, the target\
2.String, method name\
3.Var..., the required parameters of the method\
Example: 
```java
executable.invokeMethod(stringVar, "substring", JStringVar.intVar(4), JStringVar.intVar(9));
```
Generated code: 
```java
jvar_string.substring(4, 9);
```

(2) Invoke a static method in a class
```java
executable.invokeMethod(Class<?> | JClass | JInterface | JEnum, String, Var...);
```
Example (The class appeared is from BukkitAPI): 
```java
executable.invokeMethod(Material.class, "valueOf", JStringVar.stringVar("DIAMOND"));
```
Generated code: 
```java
Material.valueOf("DIAMOND");
```

(3) Invoke a method directly
My English is poor so I don't know how to explain it, but please look at the example below
```java
executable.invokeMethodDirectly(String, Var...);
```
1.String, method name\
2.Var..., the required parameters of the method\
Example: 
```java
executable.invokeMethodDirectly("example");
```
Generated code: 
```java
example();
```

(4) Invoke super method
If the parent class of the executable extends the other class, you can invoke super method
```java
executable.invokeSuperMethod(String, Var...);
```
Example: 
```java
executable.invokeSuperMethod("method");
```
Generated code: 
```java
super.method();
```

(5) Invoke this method
It's similar to "Invoke a method directly"
```java
executable.invokeThisMethod(String, Var...);
```
Example: 
```java
executable.invokeThisMethod("method");
```
Generated code: 
```java
this.method();
```

## Executable structure
It's useful to seoerate some variables.

(1) Executable structure
```java
executable.addExecutableStructure(Parameter<JExecutable>);
```
Parameter<> is a function class in my Useless api: https://github.com/Ocean-Project/UselessJava\
Example: 
```java
executable.addExecutableStructure((exec) -> {
    //Do sth
});
```
Generated code:
```java
{
    //Do sth
}
```

(2) Synchronized structure
```java
executable.addSynchronizedStructure(Var, DuParameter<JExecutable>);
```
Example: 
```java
executable.addSynchronizedStructure(someVar, (exec) -> {
    //Do sth
});
```
Generated code:
```java
synchronized (The value of some var) {
    //Do sth
}
```

## If-Else structure
To create an if-else structure, you need import 'net.deechael.dcg.creator.IfElseCreator' class\
The usage of IfElseCreator please see Misc category
```java
executable.ifElse(Requirement, Parameter<JExecutable>);
```
To get a requirement, please see Misc category\
Example:
```java
executable.ifElse(Requirement.isEqual(someVar, Var.nullVar()), (exec) -> {
    exec.invokeMethod(Var.staticField(System.class, "out"), "println", JStringVar.stringVar("Success! You are in if structure"));
}).elseIf(Requirement.isInstanceof(someVar, String.class), (exec) -> {
    exec.invokeMethod(Var.staticField(System.class, "out"), "println", JStringVar.stringVar("It's string!"));
}).done();
```
Generated code:
```java
if (someVar == null) {
    java.lang.System.out.println("Success! You are in if structure");
} else if (someVar instanceof java.lang.String) {
    java.lang.System.out.println("It's string!");}
```

## INNER CLASSES
### JExecutable4InnerStructure
No feature was added

### JExecutable4Loop
WIP

### JExecutable4Switch
WIP

# JExecutableParametered
WIP

# JMethod
WIP

# JConstructor
WIP

# JAbstractMethod
WIP

# JNativeMethod
WIP

# JInterfaceMethod
WIP

# JInterfaceMethodDefaulted
WIP