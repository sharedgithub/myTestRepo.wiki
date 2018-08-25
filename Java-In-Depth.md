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

### Mehonds

void methods can have return statement in the function as 

return;


