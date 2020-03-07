## History of .NET and C

1. C# was released with VS code on 2002.
- At this time it looked like Java and it was a good alternative to Java on the Windows platform. However it lacked the functionality and capabilities that we have today. 
2. Version 2.0 and 3.0 had some major features.
- This version brought on iterators using foreach loops, it helped with the readabilty of the code. It also used generics that helped retain the type safety. Version 3.0 helped pave the way for C# into being an object-oriented/functional language. 
It was separating itself from Java.
3. The most recent now is version 7.0.
- The features that were introduced allowed us write very clean code. 
4. .NET is a cross-platform. 
- It is supported by Windows, macOS, and Linux and is updated frequently for security and quality. They are tested on Microsoft maintained servers.
5. Creating your first .NET application
- after installation of .NET Core SDK, you would first open the command line and enter `dotnet new console` then `dotnet run`. The next output should be hello world. 

## Tooling 
1. .exe is the output of the app you are building.
- It is the file extension that is short for executable for the application you are building. To run the app, you would have to run it from the command line. I did not know you can do this, in your finder, you can just cd copy the pathway from the finder into your command line to access your file.

2. Managed code is code where the execution is managed by a run time such as Common Language Runtime (CLR).
- What it does is, it takes the code then compiles into machine code to execute. For unmanaged code, the programmer is essentially in charge of everything such as memory management and security which is burdensome to programmers.

3. Intermediate Language (IL - code that is written in high lvl .NET languages) is when you have compiled code such as C# and you do not get machine code.
- This is different from languages that runs on top of runtime. Once your intermediate language is produced, it is then to be ran and CLR takes over and does just-in-time compiling (JIT). This turns your IL into machine and then it can be ran by a CPU. IL is also called Common Intermediate Language (CIL) or Microsoft Intermediate Language (MSIL).

4. Managed data is when runtime automatically handles/manages objects and releases them when they are not being used anymore. 
- You can you un/managed data in .NET Framework application if our code is managed. Although, we might not always knows when our data is being managed.

5. CLR lets it be easy to design where objects interact across different languages.
- Although different languages, they can communicate. This is possible because language compilers/tools use a common system type defined by the runtime and follow its rules.

## C# Language
1. C# is an object-oriented language.
- It is simpler compared to C and C++ but more flexible than Java. 
- C# also supports encapsulation, inheritance, and polymorphism. It is easy to develop software components using language constructs such as:  
 **Delegates**- encapsulated method signatures. Enables type-safe event notifications.  
**Properties**- serves as accessors for private member variables.  
**Attributes**- provides declarative metadata on types at the runtime.  
**XML doc comments**  
**LINQ**- Language-Integrated Query. Helps built-in query capabilities across data sources.  
- Interop helps C# programs to do mostly anything that C++ apps can do and even supports pointers and concepts of unsafe code.
- When a program is executed, it is loaded into the Common Language Runtime . If security requirements are met, the CLR performs Just-in-Time compilation that coverts IL into native machine instructions.  

2. Arrays - Declaring an array, you specify the type of its elements. 
- Specify `object` as its type to store elements of any type and the number of dimensions and length are established when the array is created with the values not being able to change. 
- Ex of syntax: `int[] array = new int[5];`
- Arrays are objects in C#.

3. There are many different types of arrays. Such as:
- **Single-Dimensional Arrays** - `new` operator initializes the array elements to the default values and must be used when you assign an array to a variable without initialization. Length specifiers are not needed when its supplied already by the num of elements in the list. 
- **Multidimensional Arrays** - These are arrays with more than one dimension. Syntax to create a 2 dimensional array of four rows and two columns: `int[,] array = new int[4, 2];` 
- **Jagged Arrays** - this is an array of arrays and can be different dimensions and sizes. The elements are type reference that initializes to null.
