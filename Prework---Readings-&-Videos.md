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

4. 
5. 