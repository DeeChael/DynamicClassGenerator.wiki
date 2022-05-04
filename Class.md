# JClass
## Create
It's easy to create a new class
Just like this:\
`JClass myFirstJClass = new JClass(Level.PUBLIC, null, "MyFirstJClass");`\
Let's introduce the arguments of this line!\
1.The third argument which is set as "Level.PUBLIC" is the level of the class, it can be set as "public", "private", "protected" or ""(UNNAMED). Because this is in DCG, so it must be set to Level.PUBLIC, or else will throw an error. It's required an enum "Level"\
2.The first argument which is set as null, is the package name of the class. It's nullable because package isn't too useful in DCG, however, you should better to set it as not a null, because maybe there will be another class whose name is same as yours. It's required a String object\
3.The second argument which is set as "MyFirstJClass" is the name of the class, I think I needn't say too much about that. It's required a String object\
 \
OK, now you got a JClass object!

For advanced feature, you can make the JClass an abstract class or a final class\
`JClass abstractClass = new JClass(Level.PUBLIC, null, "AbstractClass", true);`\
`JClass finalClass = new JClass(Level.PUBLIC, null, "FinalClass", false, true);`\
The fourth parameter means whether the class is abstract or not\
The fifth parameter means whether the class is final or not\
But if you set these two parameters all true, this JClass will be an abstract class because DCG will check if the fourth parameter is true first
 
## Importation
Import the class you need use, or else DCG can't find the class you used in JClass object and will fail to generate class\
To import a class which has been loaded into JVM: `myFirstJClass.importClass(com.example.ExampleClass.class);`\
To import a DCG class: `myFirstJClass.importClass(JClass|JInterface|JEnum);`\
To import static: `myFirstJClass.importStatic("java.util.Map.Entry");`\
Attention: Because importing static doesn't has a clear definition, the parameter type of importStatic method is string
 
## Extend and implement
To extend a class, you can invoke this method:\
`myFirstJClass.extend(com.example.ExampleClass.class);`\
and you can get the field which is protected or public in this class,\
to use the field, you can get the JField by invoking `JField field = myFirstJClass.getField(String);`, the String object is the name of the field, if the name of the field you are finding starts with "jfield_", it will only find it in DCG classes.\
To implement an interface, just invoke `myFirstJClass.implement(com.example.ExampleInterface.class);` or you can implement a JInterface with this method as well\
Attention: it will throw an error if the argument class is not an interface!
 
## Add a field
Oh well, as we talked get JField, let's talk about how to create a JField:\
`myFirstJClass.addField(Level.PRIVATE, String.class, "name", false, false)`\
Well there is the introduction of the arguments:\
1.The level of the field, can be all 4 level types: PUBLIC, PRIVATE, PROTECTED, UNNAMED\
2.The type of the field, can be any class type\
3.The name of the field, will be add prefix "jfield_" automatically\
4.A boolean, it means that this field is final or not. true - is final, false - not final\
5.A boolean, it means that this field is static or not. true - is static, false - not static\
So the code generated will look like this:\
`private String name;`\
So don't forget initialize the field in your consturcotr!\
Return a JField object

## Add a constructor
Just invoke it!\
`JConstructor constructor = myFirstJClass.addConstructor(Level.PUBLIC);`\
It just needs a level to confirm whether user can invoke constructor (Well actually this is useless, because the generated class should be invoked with reflection, and reflection can invoke both public and private constructor. The only difference between them is that invoke a private constructor need unlock it with `constructor.setAccessible(true);`\
How to edit JConstructor is in Executable category\
Return a JConstructor object

## Add a method
There are two method can add a method:\
(1).`myFirstJClass.addMethod(Level.PUBLIC, "testMethod", false, false, false);` - will create a method return void\
(2).`myFirstJClass.addMethod(String.class, Level.PUBLIC, "testMethod2", false, false, false);` - will create a method return String\
Because there is only one difference between these two ways, and I think you can understand what the difference is, I will just introduce the second way:\
1.A Class object or a DCG class like JClass, JInterface, JEnum or JAnnotation, it is the type of the object returned.\
2.Level enum item, I think I don't need to introduce it\
3.A string, it's the name of the method\
4.boolean, if true, this method will be a static method\
5.booealn, if true, this method will be a final method\
6.boolean, if true, this method will be a synchronized method\
It won't add anything to the method automatically, so the real method name is "testMethod" and "testMethod2"\
Return a JMethod object

In version 1.03.0, you can add abstract method and native method!\
However if you want to add an abstract method you should make the JClass object an abstract class first. See [#Create](https://github.com/Ocean-Project/DynamicClassGenerator/wiki/Class#create)

To add an abstract method:\
JAbstractMethod abstractMethod = abstractClass.addAbstractMethod(String.class, Level.PUBLIC, "abstractMe");\
Return a JAbstractMethod

To add a native method:\
JNativeMethod abstractMethod = myFirstJClass.addANativeMethod(String.class, Level.PUBLIC, "nativeMe", false, false);\
the fourth means whether this method is static or not\
the fifth means whether this method is final or not\
Return a JNativeMethod

## Add an annotation
You can add Annotation to the class like the Mod annotation in Forge.\
`Map<String, JStringVar> arguments = new HashMap<>();`\
`arguments.put("modid", JStringVar.stringVar("mfjc"));`\
`arguments.put("name", JStringVar.stringVar("My First JClass"));`\
`arguments.put("version", JStringVar.stringVar("1.00.0"));`\
`...`\
`myFirstJClass.addAnnotation(Mod.class, arguments)`\
Because annotation only accept these types: Array, String, int, double, short, float, long, byte, char, Class<?> and Enum, so I created JStringVar, it can translate these to a var.\
Var is the most important part of DCG, it will be introduced in Misc category

## Add inner classes
You know, there is a feature in java, you can make a class in a class such as "java.util.Map.Entry"\
DCG supports this in 1.03.0.\
To add a class to this class as an inner class: `myFirstJClass.addInner(JClass|JInterface|JEnum);`

## Generate the class
If you have finished all the think, just invoke the method "JGenerator.generate(myFirstJClass);", it will return a Class<?> object.\
Use it with reflection and you will get all you did with DCG!

# JInterface
Added in 1.03.0\
Because there are a lot of similarities between JClass and JInterface, so I will only introduce the different feature

## Add method
Add a method return void: `myFirstJInterface.addMethod("test")`\
Add a method: `myFirstJInterface.addMethod(Class<?> | JClass | JInterface | JEnum, "test")`\
All returns a JInterfaceMethod object

And there is a feature named defualt method, meaning you can implement a method in an interface directly:\
Add a defualt method return void: `myFirstJInterface.addDefaultedMethod("test")`\
Add a defualt method: `myFirstJInterface.addDefaultedMethod(Class<?> | JClass | JInterface | JEnum, "test")`\
All returns a JInterfaceMethodDefaulted object

# JEnum
Added in 1.03.0\
Because there are a lot of similarities between JClass and JEnum, so I will only introduce the different feature

## Add constructor
Because all constructors of an enum class is private, you don't need to set the level of the constructor:\
`myFirstJEnum.addConstructor();`
It returns a JConstructor

## Add elements
Because this is an enum class, it needs to be added elements\
`myFirstJEnum.addElement(String, Var...)`\
The first parameter is the name of the element, you are suggested to make it be composed of capital letters\
The second parameter is the require parameters defined by constructor\
If you don't add any constructor, you can certainly ignore the "Var..." parameter

#Get an enum var
It's easy, just invoke it: `myFisrtJEnum.valueOf(String)`