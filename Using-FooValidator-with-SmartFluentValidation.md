
# Tutorial: Using `FooValidator` with `SmartFluentValidation`

This tutorial demonstrates how to use the `SmartFluentValidation` attribute with a custom validator, `FooValidator`, to enforce property validation dynamically at runtime.

This requires the `DuckType.Adaptors.FluentValidation` package which is build upon the `FluentValidation` library.

---

## **Overview**

The `SmartFluentValidation` attribute allows you to attach validation rules defined in a FluentValidation validator class to your smart object. This tutorial will guide you through:

1. Defining a class and validator.
2. Applying `SmartFluentValidation`.
3. Using the smart object to enforce validation rules.

---

## **Step 1: Define the Class to Validate**

Start with a simple class representing the object to validate. In this case, we have a `Foo` class with three properties: `Min`, `Max`, and `Value`.

### Code:
```csharp
[SmartFluentValidation(typeof(FooValidator))]
public class Foo
{
    public int Min { get; set; }
    public int Max { get; set; }
    public int Value { get; set; }
}
```

The `SmartFluentValidation` attribute links the `Foo` class to the `FooValidator`.

---

## **Step 2: Create the FluentValidation Validator**

Next, define a custom validator for the `Foo` class. This validator ensures that the `Value` property is always between `Min` and `Max`.

### Code:
```csharp
public class FooValidator : AbstractValidator<IFoo>
{
    public FooValidator()
    {
        RuleFor(f => f.Value)
            .Must((foo, value) => foo.Min <= value && value <= foo.Max)
            .WithMessage(actual => $"Value {actual.Value} must be between {actual.Min} and {actual.Max}");
    }
}
```

### **Explanation:**
1. **Rule Definition:**  
   The `RuleFor(f => f.Value)` defines a rule for the `Value` property.
   
2. **Custom Condition:**  
   The `Must` method applies a custom condition to ensure `Value` lies between `Min` and `Max`.

3. **Error Message:**  
   The `WithMessage` method provides a descriptive error message when validation fails.

---

## **Step 3: Use the Smart Object**

With the `SmartFluentValidation` attribute and `FooValidator` in place, you can now create a smart object and apply the validation dynamically.

### Example Usage:
```csharp
var foo = new Foo().MakeSmart();

// Set properties within valid ranges
foo.Max = 10; 
foo.Value = 5; // Valid value
Console.WriteLine($"Value: {foo.Value}"); // Output: Value: 5

// Attempt to set an invalid value
foo.Value = 15; // Throws SmartException
```

---

## **Step-by-Step Explanation**

1. **Create a Smart Object:**  
   The `MakeSmart()` method converts the `Foo` object into a smart object that enforces the validation rules defined in `FooValidator`.

2. **Set Valid Values:**  
   Assigning values to the `Value` property that satisfy the rule (`Min <= Value <= Max`) works as expected.

3. **Set Invalid Values:**  
   Assigning a value outside the range will throw a `SmartException` with the error message defined in the validator.

---

## **Handling Exceptions**

When a validation rule is violated, a `SmartException` is thrown. You can handle this exception to gracefully manage invalid inputs.

### Example:
```csharp
try
{
    foo.Value = 15; // This will throw
}
catch (SmartException ex)
{
    Console.WriteLine($"Validation failed: {ex.Message}");
}
```

Output:
```
Validation failed: Value 15 must be between 0 and 10
```

---

## **Advantages of This Approach**

1. **Centralized Validation Logic:**  
   Validation rules are defined in a single place (the `FooValidator`), keeping your business objects clean and focused.

2. **Dynamic Enforcement:**  
   Validation is applied at runtime, ensuring invalid data cannot be set programmatically.

3. **Reusable Validators:**  
   The `FooValidator` can be reused across different parts of your application.

4. **Integration with FluentValidation:**  
   By leveraging FluentValidation, you gain access to a rich set of validation tools and customization options.

---

## **Full Example Code**

Here’s the complete code for reference:

```csharp
using FluentValidation;
using System;

[SmartFluentValidation(typeof(FooValidator))]
public class Foo
{
    public int Min { get; set; }
    public int Max { get; set; }
    public int Value { get; set; }
}

public interface IFoo
{
    int Min { get; set; }
    int Max { get; set; }
    int Value { get; set; }
}

public class FooValidator : AbstractValidator<IFoo>
{
    public FooValidator()
    {
        RuleFor(f => f.Value)
            .Must((foo, value) => foo.Min <= value && value <= foo.Max)
            .WithMessage(actual => $"Value {actual.Value} must be between {actual.Min} and {actual.Max}");
    }
}

class Program
{
    static void Main()
    {
        var foo = new Foo().MakeSmart();
        
        // Valid scenario
        foo.Min = 0;
        foo.Max = 10;
        foo.Value = 5; // Works fine
        Console.WriteLine($"Value: {foo.Value}");

        // Invalid scenario
        try
        {
            foo.Value = 15; // Throws exception
        }
        catch (SmartException ex)
        {
            Console.WriteLine($"Validation failed: {ex.Message}");
        }
    }
}
```

---

## **Conclusion**

By combining `SmartFluentValidation` with FluentValidation, you can enforce complex validation rules dynamically at runtime. This approach ensures clean, centralized validation logic and keeps your business objects free from repetitive validation code. It’s a powerful tool for building robust, maintainable applications.
