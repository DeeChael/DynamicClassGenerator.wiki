# Create your first JClass object!
It's easy to create a new class
Just like this:\
`JClass myFirstJClass = new JClass(null, "MyFirstJClass", Level.PUBLIC);`\
Let's introduce the arguments of this line!\
1.The first argument which is set as null, is the package name of the class. It's nullable because package isn't too useful in DCG, however, you should better to set it as not a null, because maybe there will be another class whose name is same as yours. It's required a String object\
2.The second argument which is set as "MyFirstJClass" is the name of the class, I think I needn't say too much about that. It's required a String object\
3.The third argument which is set as "Level.PUBLIC" is the level of the class, it can be set as "public", "private", "protected" or ""(UNNAMED). Because this is in DCG, so it must be set to Level.PUBLIC, or else will throw an error. It's required an enum "Level"\
 \
OK, now you got a JClass object!
 
# Import classes
Import the class you need use, or else DCG can't find the class you used in JClass object and will fail to generate class\
`myFirstJClass.importClass(com.example.ExampleClass.class);`
 
# Extend and implement
To extend a class, you can invoke this method:\
`myFirstJClass.extend(com.example.ExampleClass.class);`\
and you can get the field which is protected or public in this class,\
to use the field, you can get the JField by invoking `JField field = myFirstJClass.getField_parentClass(String);`, the String object is the name of the field.\
To implement an interface, just invoke `myFirstJClass.implement(com.example.ExampleInterface.class);`\
Attention: it will throw an error if the argument class is not an interface!
 
# Add a field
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
So don't forget initialize the field in your consturcotr!

# Add a constructor
Just invoke it!\
`JConstructor constructor = myFirstJClass.addConstructor(Level.PUBLIC);`\
It just needs a level to confirm whether user can invoke constructor (Well actually this is useless, because the generated class should be invoked with reflection, and reflection can invoke both public and private constructor. The only difference between them is that invoke a private constructor need unlock it with `constructor.setAccessible(true);`\
How to edit JConstructor is in JExecutable category

# Add a method
There are two method can add a method:\
1.`myFirstJClass.addMethod(Level.PUBLIC, "testMethod");` - will create a method return void\
2.`myFirstJClass.addMethod(String.class, Level.PUBLIC, "testMethod2");` - will create a method return String\
I think you can understand the difference.\
It won't add anything to the method automatically, so the real method name is "testMethod" and "testMethod2"

# Add an annotation
You can add Annotation to the class like the Mod annotation in Forge.\
`Map<String, JStringVar> arguments = new HashMap<>();`\
`arguments.put("modid", JStringVar.stringVar("mfjc"));`\
`arguments.put("name", JStringVar.stringVar("My First JClass"));`\
`arguments.put("version", JStringVar.stringVar("1.00.0"));`\
`...`\
`myFirstJClass.addAnnotation(Mod.class, arguments)`\
Because annotation only accept these types: Array, String, int, double, short, float, long, byte, char, Class<?> and Enum, so I created JStringVar, it can translate these to a var.\
Var is the most important part of DCG, it will be introduced in Misc category

# Generate the class
If you have finished all the think, just invoke the method "myFirstJClass.generate()", it will return a Class<?> object.
Use it with reflection and you will get all you did with DCG!