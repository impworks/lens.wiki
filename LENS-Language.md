Welcome to the homepage of LENS scripting language!

The name "LENS" stands for "Language for Embeddable .NET Scripting", which pretty much explains the purpose of yet another programming language - to provide a way for .NET developers to embed a fully-featured scripting language into their project by just referencing a single assembly.

The compiler supports the following features:

* *Full access* to any .NET types and assemblies referenced by your host project
* Import of types, methods and even values from host into the script
* Declaration of types and functions inside the script
* Local type inference allows for light and conscise syntax
* Anonymous functions with closures
* Extension methods can be called or defined
* Overloaded operators support
* Basic optimizations like constant unrolling

The compiled code can be either executed on the fly or saved into an `.exe` or `.dll` assembly.