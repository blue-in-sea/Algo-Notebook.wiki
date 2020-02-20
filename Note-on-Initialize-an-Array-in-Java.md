## Array Initializations & Declarations
The following shows the declaration of an array, but the array is not initialized:

`int[] array = new int[3];`

The following shows the declaration as well as initialization of the array:

`int[] array = {1, 2, 3};`

The following shows the declaration as well as initialization of the array. But this third one shows the property of anonymous array-object creation which is pointed by a reference variable "array", so if we write just `new int[]{1,2,3};` then this is how anonymous array-object can be created.

`int[] array = new int[]{1, 2, 3};`

## How to initialize an array in Java
If you want to initialize an array, try using [Array Initializer](https://docs.oracle.com/javase/specs/jls/se8/html/jls-10.html#jls-10.6):

`int[] data = {10,20,30,40,50,60,71,80,90,91};`

// or

`int[] data;`

`data = new int[] {10,20,30,40,50,60,71,80,90,91};`

## Common APIs
[Initializing Arrays in Java](https://www.baeldung.com/java-initialize-array)
* Arrays.fill()
* Arrays.copyOf()
* Arrays.setAll()
* ArrayUtils.clone()

