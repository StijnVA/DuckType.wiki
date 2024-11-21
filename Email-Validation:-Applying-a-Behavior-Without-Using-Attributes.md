Applying a Behavior Without Using Attributes
Sometimes, you may want to apply behaviors dynamically without decorating properties with attributes. This approach gives you flexibility, allowing behaviors to be configured programmatically based on specific conditions or contexts. In this tutorial, we’ll demonstrate how to enforce email validation using the AllowOnlyEmailAddress behavior without defining an attribute.

Step 1: Define Your Class
Let’s start with a simple class that contains the property you want to validate. In this example, we have a class called MyClass with an EmailAddress property:

csharp
Code kopiëren
public class MyClass
{
    public virtual string EmailAddress { get; set; }
}
Step 2: Apply the Behavior Dynamically
Instead of using attributes, you can configure the behavior for a property using the GetSmartController() method. This allows you to explicitly add behaviors to properties at runtime.

Example Test Code:
csharp
Code kopiëren
[Fact]
public void TheSmartEmailPropertyShouldThrowAnExceptionWhenSetWithAnInvalidValue_Fluent()
{
    // Step 1: Create an instance of the class
    var original = new MyClass();

    // Step 2: Convert the object into a "smart" instance
    var smart = original.MakeSmart();

    // Step 3: Access the SmartController and apply the behavior
    smart.GetSmartController()
        .ForProperty(e => e.EmailAddress) // Specify the property
        .AddBehavior(new AllowOnlyEmailAddress()); // Add the email validation behavior

    // Step 4: Try setting an invalid email address and verify the behavior
    smart.Invoking(s => s.EmailAddress = "notAnEmailAddress")
        .Should().Throw<SmartException>(); // Expect an exception for invalid email
}
