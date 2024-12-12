# BetweenBoundariesInt Attribute Documentation

## Overview
The `BetweenBoundariesInt` attribute is a custom attribute in the `DuckType` library that enforces value constraints on integer properties. It ensures that the value assigned to a property falls within a defined range. When a value outside the defined boundaries is assigned, the behavior depends on the configured `CompensationBehavior`.

## Namespace
```csharp
DuckType.Attributes
```

## Usage
The `BetweenBoundariesInt` attribute is applied to properties of type `int` to define the allowed range for their values. It supports optional compensation behaviors to handle out-of-range values.

### Syntax
```csharp
[BetweenBoundariesInt(minValue, maxValue, CompensationBehavior)]
```

- **`minValue`** *(int)*: The minimum allowable value.
- **`maxValue`** *(int)*: The maximum allowable value.
- **`CompensationBehavior`** *(optional, default = ThrowException)*: Specifies how to handle values outside the boundaries.

## Compensation Behaviors
The `CompensationBehavior` enum defines how to handle out-of-range values:

- **`ThrowException`**: Throws an `ArgumentOutOfRangeException` when an out-of-range value is assigned.
- **`IgnoreChange`**: Ignores the assignment and retains the current property value.
- **`ApplyBoundary`**: Adjusts the value to the nearest boundary (min or max).

## Example
Here is an example implementation of the `BetweenBoundariesInt` attribute:

### Code Example
```csharp
public class MyClass
{
    [BetweenBoundariesInt(-5, 5)]
    public virtual int MyInt { get; set; }

    [BetweenBoundariesInt(-5, 5, CompensationBehavior.IgnoreChange)]
    public virtual int MyIntIgnoreChange { get; set; }

    [BetweenBoundariesInt(-5, 5, CompensationBehavior.ApplyBoundary)]
    public virtual int MyIntApplyBoundary { get; set; }
}
```

## Unit Tests
The following tests demonstrate the behavior of the `BetweenBoundariesInt` attribute under different conditions.

### Tests for Basic Behavior
#### Setting a Value Within Boundaries
```csharp
[Fact]
public void SetAValueBetweenBoundaries()
{
    var myClass = new MyClass { MyInt = 0 }.MakeSmart();
    myClass.MyInt = 4;
    myClass.MyInt.Should().Be(4);
}
```

#### Setting a Value Outside Boundaries (Default Behavior)
```csharp
[Fact]
public void SetAValueOutsideBoundaries()
{
    var myClass = new MyClass { MyInt = 0 }.MakeSmart();
    var action = myClass.Invoking(e => e.MyInt = 6);
    action.Should().Throw<ArgumentOutOfRangeException>();
}
```

### Tests for Compensation Behaviors
#### Ignore Change Behavior
```csharp
[Fact]
public void SetAValueOutsideBoundariesIgnoreChange()
{
    var myClass = new MyClass { MyIntIgnoreChange = 4 }.MakeSmart();
    myClass.MyIntIgnoreChange = 6;
    myClass.MyIntIgnoreChange.Should().Be(4);
}
```

#### Apply Boundary Behavior (Max)
```csharp
[Fact]
public void SetAValueOutsideBoundariesApplyBoundaryMax()
{
    var myClass = new MyClass { MyIntApplyBoundary = 4 }.MakeSmart();
    myClass.MyIntApplyBoundary = 6;
    myClass.MyIntApplyBoundary.Should().Be(5);
}
```

#### Apply Boundary Behavior (Min)
```csharp
[Fact]
public void SetAValueOutsideBoundariesApplyBoundaryMin()
{
    var myClass = new MyClass { MyIntApplyBoundary = 4 }.MakeSmart();
    myClass.MyIntApplyBoundary = -10;
    myClass.MyIntApplyBoundary.Should().Be(-5);
}
```

## Notes
- The attribute can be extended or combined with other behaviors in the `DuckType` library.
- Similar attributes, such as `BetweenBoundariesLong`, can be used for other data types like `long`.

### See Also
- `BetweenBoundariesLong`
- `CompensationBehavior`
- `DuckType.Behaviors`

