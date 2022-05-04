# Dynamic Class Generator Wiki

**Hello there!**\
I think you are troubling how to use this library, so there are some useful examples and tutorials for you!\
Making sure that you have load your libraries file by invoking the method "loadLibrary(File)" in "JGenerator" class (You don't need to invoke this method if you just compile your libraries in your program jar file), or else there will be some errors being thrown!

**Let's start!**\
Start from creating your first JClass object!

**Attention**\
Because DCG is generating all classes dynamically, so you can just use the class generated with reflection.\
However, I have a solution: create an interface and write all method you will write with DCG, and create a new JClass and implement this interface, then implement all the methods in that interface.\
Then create a new object with reflection and cast it to the interface type, and just invoke the method with the interface object directly!