# Getting Started with DuckType
Welcome to the world of DuckType, a lightweight and dynamic approach to achieving flexibility in your .NET projects. If you've ever wanted your objects to quack like ducks (i.e., dynamically adapt to a specified interface) without needing rigid inheritance or boilerplate, you're in the right place. This guide will help you set up and understand DuckType's capabilities through a simple "Hello World" example.

## What is DuckType?
DuckType enables objects to dynamically conform to interfaces at runtime. It’s inspired by the "duck typing" concept: "If it looks like a duck, swims like a duck, and quacks like a duck, it must be a duck."

## Getting started
Add the library to your project.

```
dotnet add package DuckType
```

```
using System;
using DuckType.Core.Smart;

namespace DuckType.HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            // Create an anonymous object
            var duck = new { Msg = "Hello World" }
                .DuckType<IDuck>(); // Cast it dynamically to IDuck

            // Print the message using the dynamically adapted interface
            Print(duck);
        }

        private static void Print(IDuck duck)
        {
            Console.WriteLine(duck.Msg);
        }
    }

    // Define an interface that the duck should conform to
    public interface IDuck
    {
        string Msg { get; set; }
    }
}
```
