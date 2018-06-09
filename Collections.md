Some of the common methods in objects class java.lang.Object

![](http://apprize.info/javascript/oca_2/oca_2.files/image1165.jpg)

The bottom line is this: If you want objects of your class to be used as keys for a hashtable (or as elements in any data structure that uses equivalency for searching for—and/or retrieving—an object), then you must override equals() so that two different instances can be considered the same
"If two objects are equal using Object class equals method, then the hashcode method should give the same value for these two objects.". Hence it is required to override hashcode methods along with the equals method.

Basically if you have your own data type and you want to use collections over it then do the above

![](http://apprize.info/javascript/oca_2/oca_2.files/image1184.jpg)

notice map does not extend collection

collections can hold Objects but not primitives.hence we use wrapper class.

subflavours of collections : sorted unsorted ordered unorderd

some collections use hashing to store and retrieve data all those collections starts with "Hash"

Autoboxing is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes.

Converting arrays to list we can use below

List l1=Arrays.asList(array);
Object[] o=l1.toArray();

![](http://apprize.info/javascript/oca_2/oca_2.files/image1256.jpg)

![](http://apprize.info/javascript/oca_2/oca_2.files/image1257.jpg)
