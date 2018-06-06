For the most part, the various pieces (methods, variables, and objects) of Java programs live in one of two places in memory: the stack or the heap

Instance variables and objects live on the heap.

Local variables live on the stack.

Example:????


This is legal declaration 

int a, b=2, c=b+2;

###Button b= new Button();

Makes a reference variable named b, of type Button

Creates a new Button object on the heap

Assigns the newly created Button object to the reference variable b


### Variable scope

Static variables have the longest scope; they are created when the class is loaded, and they survive as long as the class stays loaded in the Java Virtual Machine (JVM).

Instance variables are the next most long-lived; they are created when a new instance is created, and they live until the instance is removed.

Local variables are next; they live as long as their method remains on the stack. As we’ll soon see, however, local variables can be alive and still be “out of scope.”

Block variables live only as long as the code block is executing. for(int i=2;i<20,i++) here i is block variable

### Garbage collector

making sure that the heap has as much free space as possible

The garbage collector is under the control of the JVM; JVM decides when to run the garbage collector.

