What MS doc says:
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/

Generics overview
1. Use generic types to maximize code reuse, type safety, and performance.
2. The most common use of generics is to create collection classes.
3. The .NET class library contains several generic collection classes in the System.Collections.Generic namespace. These should be used whenever possible instead of classes such as ArrayList in the System.Collections namespace.
4. You can create your own generic interfaces, classes, methods, events, and delegates.
5. Generic classes may be constrained to enable access to methods on particular data types.
6. Information on the types that are used in a generic data type may be obtained at run-time by using reflection.

My understanding:
1. Classes/Interfaces that use Generic helps other developer to understand what type is required when extending existing functions (A 'class type' contract)
2. Increase performance for boxing/unboxing
3. Type safe