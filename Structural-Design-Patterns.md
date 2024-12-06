**Structural Design Patterns** focus on composing classes and objects to form larger structures while maintaining the independence of the involved components. By connecting objects and classes in a clear way, structural design patterns ensure that complex relationships are organized, making them easier to understand and maintain. As existing code isn't modified much, the program remains flexible, and easy to maintain and modify. The 7 structural patterns are:

1. **Adapter**: Converts the interface of a class into another interface that a client expects. This pattern enables classes with incompatible interfaces to work together without modifying their source code.

2. **Bridge**: Decouples an abstraction from its implementation, allowing the two to evolve independently. This pattern is especially useful when a system's abstractions and implementations are likely to vary frequently.

3. **Composite**: Composes objects into tree structures to represent part-whole hierarchies. It allows clients to treat individual objects and groups of objects uniformly, simplifying complex hierarchies.

4. **Decorator**: Dynamically adds behavior or responsibilities to an object at runtime without altering its structure. This pattern provides a flexible alternative to subclassing for extending functionality.

5. **Facade**: Provides a unified, simplified interface to a complex subsystem. This pattern reduces the complexity of interacting with multiple classes, making a subsystem easier to use.

6. **Flyweight**: Minimizes memory usage by sharing as much data as possible with other similar objects. This pattern is ideal for applications with large numbers of similar objects that would otherwise consume excessive memory.

7. **Proxy**: Provides a surrogate or placeholder object that controls access to another object. This pattern is often used to implement lazy initialization, logging, or access control in a system.

To demonstrate structural design patterns, let's start with a common base code for managing shapes (e.g., Circle and Rectangle). We'll modify this base code using each structural pattern, showing how it transforms the code to address specific scenarios.

We begin with a simple interface for shapes and two concrete implementations:
<img width="395" alt="Screenshot 2024-12-06 at 3 56 56 PM" src="https://github.com/user-attachments/assets/2eea73eb-dc34-4a7d-953d-2b2cbd07ac7a">

