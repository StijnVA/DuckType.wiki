# Enforcing Email Validation with Smart Behaviors

This guide will walk you through the process of creating and applying a smart behavior to enforce email validation using `SmartProperty` in your .NET project. By the end of this tutorial, you’ll have a reusable attribute that validates email addresses and prevents invalid values from being assigned.

The AllowOnlyEmailAddress exists in the package DuckType. This tutorial shows how you could have build it using the DuckType.Core package, as an example to build your own.

---

## Overview

Using the power of `SmartProperty`, you can easily enforce validation rules on properties. In this example, we'll:
1. Create a custom **Behavior** for email validation.
2. Create a corresponding **Attribute** that applies this behavior to properties.
3. Apply the attribute to a property in an interface.
4. Use and test the validation logic.

---

## Step 1: Create the Behavior

The **Behavior** encapsulates the validation logic. For email validation, we use a regular expression to verify the format of an email address.

### Code:
```csharp
public class AllowOnlyEmailAddress : AllowOnlyRegexMatch
{
    // Credits to bortzmeyer https://stackoverflow.com/a/201378/2968001
    const string ValidEmailRegex = @"(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|""(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*"")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])";

    public AllowOnlyEmailAddress() : base(ValidEmailRegex)
    {
    }
}
```

This behavior uses a robust regular expression to validate email addresses. Any value not matching the pattern will result in a validation error.

---

## Step 2: Create the Attribute

The **Attribute** acts as a bridge, associating the behavior with a property.

### Code:
```csharp
public class SmartEmailAttribute : Attribute, ISmartPropertyAttribute<string>
{
    public ISmartPropertyBehavior<string> GetBehavior(IResolver _)
    {
        return new AllowOnlyEmailAddress();
    }

    ISmartBehavior ISmartAttribute.GetBehavior(IResolver resolver)
    {
        return GetBehavior(resolver);
    }
}
```

By implementing `ISmartPropertyAttribute<string>`, this attribute can define the behavior for string properties.

---

## Step 3: Apply the Attribute to an Interface Property

To enforce email validation, apply the `SmartEmailAttribute` to the desired property in an interface or class.

### Code:
```csharp
public interface IMyClass
{
    [SmartEmail]
    string EmailAddress { get; set; }
}

public class MyClassFromInterface : IMyClass
{
    [SmartEmail] 
    public string EmailAddress { get; set; }
}
```

---

## Step 4: Use the Smart Property

You can now use the `SmartProperty` to enforce the email validation logic at runtime.

### Valid Usage:
```csharp
[Fact]
public void TheSmartEmailPropertyCanBeSetWithAValidValue_Interface()
{
    IMyClass original = new MyClassFromInterface();
    var smart = original.MakeSmart();
    smart.EmailAddress = "eddy.freddy@example.com";
    smart.EmailAddress.Should().Be("eddy.freddy@example.com");
}
```

### Invalid Usage:
When trying to set an invalid email address, a `SmartException` will be thrown:
```csharp
[Fact]
public void TheSmartEmailPropertyWillNotBeSetWithAnInvalidValue_Interface()
{
    IMyClass original = new MyClassFromInterface();
    var smart = original.MakeSmart();
    smart.Invoking(s =>
            s.EmailAddress = "not an email address")
        .Should().Throw<SmartException>();
}
```

---

## How It Works

1. **Define the Behavior**  
   The `AllowOnlyEmailAddress` class encapsulates the logic for email validation using a regular expression.

2. **Link the Behavior via the Attribute**  
   The `SmartEmailAttribute` applies the validation logic to properties marked with it.

3. **Runtime Validation**  
   Using `MakeSmart()`, your object becomes "smart," meaning it enforces the defined behaviors dynamically. Invalid assignments will result in a `SmartException`.

---

## Advantages

- **Decoupled Validation Logic:** Validation is managed separately from business logic, making the code cleaner and more modular.
- **Reusable Behaviors:** The `AllowOnlyEmailAddress` behavior can be applied to any property in different projects.
- **Dynamic Enforcement:** Validation happens at runtime, ensuring only valid data is processed.

---

With this setup, your properties gain powerful runtime validation while keeping your codebase clean and flexible. Happy coding!