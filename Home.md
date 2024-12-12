# DuckType Library Documentation

## Introduction

The **DuckType** library provides a powerful, flexible way to apply runtime behavior modifications to .NET objects through attribute-based configurations. Inspired by the "duck typing" paradigm, this library allows developers to dynamically enhance objects without extensive boilerplate code. The repository for this library can be found on GitHub: [DuckType Repository](https://github.com/StijnVA/DuckType).

## Features

- **Dynamic Property Enhancements**: Add runtime behaviors to properties using attributes.
- **Customizable Compensation Behaviors**: Manage property values with pre-defined or custom strategies for edge cases.
- **Type-Safe and Fluent**: Integrates seamlessly with modern .NET patterns, including fluent APIs and type safety.
- **Ease of Use**: Minimal configuration needed to get started.

## Getting Started

### Installation

To install the library, use the NuGet Package Manager:

```bash
Install-Package DuckType
```

### Basic Usage

Below are examples demonstrating how to use the DuckType library to dynamically enhance an object:

#### 1. Enhance Object Behavior Using `AsDuck`

The `AsDuck` method allows you to apply an interface to an object dynamically, providing type-safe access to its properties and methods:

```csharp
public interface IExample
{
    int Value { get; set; }
    void PrintValue();
}

// Note that this class does not implements IExample 
public class ExampleClass
{
    public int Value { get; set; }

    public void PrintValue()
    {
        Console.WriteLine($"Value: {Value}");
    }
}

// Usage
var example = new ExampleClass { Value = 42 };
var duckTyped = example.AsDuck<IExample>();
Foo(duckTyped) // duckTyped does implements IExample   
  
void Foo(IExample example){
    Console.WriteLine(example.Value); // Output: 42
    example.PrintValue(); // Output: Value: 42
}
```

#### 2. Define a Class with Attributes

Use the attributes provided by DuckType to define boundaries or behaviors for properties:

```csharp
using DuckType;
using DuckType.Attributes;
using DuckType.Behaviors;

public class MyClass
{
    [BetweenBoundariesInt(-10, 10, CompensationBehavior.ApplyBoundary)]
    public virtual int LimitedInt { get; set; }

    [BetweenBoundariesInt(0, 100, CompensationBehavior.IgnoreChange)]
    public virtual int SafeInt { get; set; }
}
```

#### 3. Enhance the Object at Runtime

Use the `MakeSmart()` extension to apply runtime behaviors to your objects:

```csharp
var myClass = new MyClass { LimitedInt = 5, SafeInt = 50 }.MakeSmart();

myClass.LimitedInt = 15; // Automatically adjusted to 10 (max boundary)
Console.WriteLine(myClass.LimitedInt); // Output: 10

myClass.SafeInt = 200; // Assignment ignored as it exceeds the boundary
Console.WriteLine(myClass.SafeInt); // Output: 50
```

#### 4. Handle Exceptions for Out-of-Bound Values

The default behavior throws an exception when a value is out of bounds:

```csharp
var myClass = new MyClass().MakeSmart();

try
{
    myClass.LimitedInt = -20; // Throws ArgumentOutOfRangeException
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine(ex.Message);
}
```

## Advanced Features

### Custom Behaviors

Developers can implement custom behaviors by extending the existing `CompensationBehavior` enum or by adding new attributes to define bespoke property logic.

### Supported Data Types

In addition to `int`, the library supports other types such as `long`, `float`, and `double`, with attributes like `BetweenBoundariesLong` and similar constructs.

## Contributing

Contributions to the DuckType library are welcome! If you encounter bugs or have feature requests, please submit an issue or pull request on the [GitHub repository](https://github.com/StijnVA/DuckType).

## License

This library is licensed under the MIT License. See the [LICENSE](https://github.com/StijnVA/DuckType/blob/main/LICENSE) file for details.

