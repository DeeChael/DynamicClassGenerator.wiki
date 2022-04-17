# Create your first JClass object!
It's easy to create a new class
Just like this:\
`JClass myFirstJClass = new JClass(null, "MyFirstJClass", Level.PUBLIC);`\
Let's introduce the arguments of this line!\
1.The first argument which is set as null, is the package name of the class. It's nullable because package isn't too useful in DCG, however, you should better to set it as not a null, because maybe there will be another class whose name is same as yours. It's required a String object\
2.The second argument which is set as "MyFirstJClass" is the name of the class, I think I needn't say too much about that. It's required a String object\
3.The third argument which is set as "Level.PUBLIC" is the level of the class, it can be set as "public", "private", "protected" or ""(UNNAMED). Because this is in DCG, so it must be set to Level.PUBLIC, or else will throw an error. It's required an enum "Level"