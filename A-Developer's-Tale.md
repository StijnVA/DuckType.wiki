# The Journey to Reinventing Role-Based Access: A Developer's Tale  

### **The Context**  
It was 2017, a year brimming with potential as I joined a team tasked with building a business portal. Excited to dive into the work, I was quickly struck by a curious decision: they were using ADO and raw SQL queries for database access. By this time, Entity Framework had already proven itself as a robust and flexible solution, perfectly suited for the task at hand.  

As I peeled back the layers, the reason behind this choice came into view. The team had a specific requirement: implement role-based access control for individual properties of business entities. And their solution? Ingenious, yet flawed.  

The approach involved wrapping each business entity in a structure they called `Entity<T>`. This wrapper was a clever gatekeeper. It was context-aware, holding the rules that determined whether a user had `NO_ACCESS`, `READ_ONLY`, or `WRITE` permissions to each property. Inside, it used reflection to enforce these rules—silently discarding disallowed operations and returning default values when access was restricted.  

On top of this, they had crafted custom UI components that dynamically adjusted their behavior based on these permissions. Labels disappeared, fields transformed into read-only text, and the interface bent itself to the user's access rights.  

```csharp
   //Something allong the line  
   var customerEntity = new Entity<Customer>(customer);

  //Where the customer could be accessed through
  customerEntity.Value
```

But this innovation came at a steep cost. The `Entity<T>` wrapper was incompatible with most off-the-shelf frameworks and components, especially those relying on iterators or reflection. What initially seemed like a solution became a bottleneck.

---

### **The Challenge**  
As the team's newest member, I was given a chance to prove my worth: devise a better solution.  

The mission was clear. We needed to replace `Entity<T>` with a new abstraction—`IEntity<T>`. The goal? Let objects integrate seamlessly with existing frameworks while preserving the ability for custom components to interrogate and enforce access rules.  

---

### **The Solution**  
After weeks of experimentation and countless iterations, the breakthrough arrived:  

```csharp
class Customer : Entity<Customer>
{
    [Dc2(Role.HR, Access.ReadWrite)]
    [Dc2(Role.CustomerService, Access.ReadOnly)]
    public string Name { get; set; }
}
```  

A few lines of elegant code in the base repository unlocked the magic. We used dynamic proxies to inject interceptors that managed read/write operations based on the user context. This allowed the objects to retain their original type, avoiding the limitations imposed by `Entity<T>`.  

Here's how it worked in practice:  

```csharp
// The customer object is a Customer, and no longer an Entity<Customer>.
Customer customer = repo.GetCustomerById(123);

// Updates the property only if executed in a user context with the HR role.
customer.Name = "test123";

// Displays the name if the context has HR or Customer Service roles.
Console.WriteLine(customer.Name);

// Returns NO_ACCESS, READ_ONLY, or WRITE depending on the user context.
var access = customer.getDcController().GetAccessRightFor(c => c.Name); 
```  

This approach not only preserved the dynamic capabilities for custom components but also opened the door for frameworks and tools to work without interference.  

---

### **The Breakthrough**  
Beyond solving the immediate problem, this effort revealed a broader principle: abstraction and generic design are the keys to resilient software. By decoupling access control from the business logic and weaving it into a flexible framework, we created a solution that was both powerful and reusable.  

---

### **The Downturn**  
Unfortunately, before we could fully realize the potential of our work, the company became the target of a hostile takeover. The team was disbanded, and the product was split across new legal entities. Our momentum came to an abrupt halt.  

---

### **Years in the Desert**  
For years, the concepts we had built haunted me. Between jobs and during stolen moments of free time, I started to rebuild them from scratch. This time, my vision was clearer: create a framework that could empower developers facing similar challenges.  

But as is often the case with hobby projects, priorities shifted, and the code gathered dust. It sat untouched for over five years—a relic of what could have been.  

---

### **A New Beginning**  
Recently, I revisited that forgotten framework. After a short review and some minor refactoring, I decided to publish it. Maybe this time, it would find its audience.  

The journey isn’t over. I don’t know where this path will lead, but for the first time in years, the possibilities feel as fresh and exciting as they did back in 2017.