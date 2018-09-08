# Type Casting => implicit or explicit

byte(8 bits) short,char(16) int,float(32) double,long(64)

### Implicit casting:> 

widening casting,  like casting int to long

int x=65; long y=x;

### Explicit casting

narrowing casting 

long y=65: int x = (int) y

so with both implicit and explicit typecast there is a chance of data loss like if you convert float to int the value after the points get truncated

=> object are stored in heap with null as there default value

arrays are basically object with fixed number of items and of same type

so for array O(1) time complexity for data access and O(N) for search

### Methods

-void methods can have return statement in the function as 

return;

 -from an instance method we can use static methods or variable
 
 -java is pass by value
 
 - 	int id=1000  so this is how this statement is stored in the memory
 	-1) logical name
	-2) value
	-3) memory  address
	
	Student s=new Student
	
	- s is refrence variable. it stores the memory address of the new student object in the heap
	- so when passing an object refrence variable we are sending memory address of the object
	-when passing primitive we pass the value of the primitive
	
	## overloading methods
	
	- the only criteria is list of parameter  should be different
	
	- if order of parameter is changed then it is valid overloading
	- if only parameter name is changed then its invalid
	- if only return type is changed then also invalid
	
	## varargs
	
	- so a method can contain only one varargs parameter. varargs is basically array of parameter and specified by three dots after the parameter
	
	"java
	
	public dosomething(int... abc, String d) is illegal
	
	public dosome(int... ac, int... dc) //illegal. can only contain one vararg at the end of the method parameter list
	
	##this
	
	when we say "this" we mean instance level things ...so this cannot be used inside static context

compiler consider explicit imported packages first to find class which mentioned without fully qualified name

import java.util.date   //explicit import
import java.sql.*     // *(star) import

Date d=new Date(); //this is class without fully qualified name 

import java.sql.Date
import java.util.Date 

the above will throw error only one Date package can be exported explicityly

import java.util.*
import java.sql.*

java.util.Date d=new java.util.Date();
java.sql.Date d=new java.sql.Date();


# String 

Java uses UTF 16 to represent characters
String is a sequence of unicode characters
String is immutable
Strings literal are created in string pool on the heap.
 if String abc; and String bcd are storing same "anuj" value then they are refering to the same value in the string pool and not two different "anuj" value. So memory is saved.
  But with the new keywork ie new String("anuj") if we make two string object then two copy of same string literal anuj is created in memory.

startwith
endswith
compareTo
substring
String.valueOf // valueOfMethod takes primitive values and give there string representation whereas toString is for string representation of objects

String s1="anuj";
String s2="anuj";

String s3=new String("anuj")
String s4=new String("anuj")

so for all the above statement one string literal "anuj" is created in the string pool first two string variable refer to same string literal
The next two variable contains two object on the heap refering to the same string literal

s1==s2 will return true whereas s3==s4 will return false

String pool also known as String table. The whole process of string creation is called string interning

on an string object we can call .intern() method so that string object refers to the same literal in string pool

like :

String a="anuj"
String b=new String(("anuj")
a==b  //false
a==b.intern() //true


##why string immutable: just check on internet for detailed solution

1) string interning  ....
2) concurency ...string by default are synchronized for multile thread...
3) Security ...if it is mutable then any hacker can change string value

### string concat

String a="hello" + "world" + 24 +34 //  helloworld2434

String b=25 + 35 + "abc" + "dkf" //60abcdkf evaluation happens from left to right

StringBuilder sb=new StringBuilder(); // sb is mutable and not synchronized

sb.append

String s=""
s+="a" // copy of  "" and a is used to make a
s+="b" //copy of a and b is used to make ab
space complexity of above method is O(N^2)
using stringbuilder it is O(N) with its append method


mutator and accessor=> setter and getter

# instance initializers

static initializers and non static initializers

class test(){

{
instance initializers
}

static{
static 
}

}