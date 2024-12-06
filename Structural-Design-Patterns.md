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

1. The Adapter Pattern allows a class with an incompatible interface to work with the Shape interface.
<img width="493" alt="Screenshot 2024-12-06 at 3 58 09 PM" src="https://github.com/user-attachments/assets/b2bdd79c-9152-47fc-a080-eeeb6e49a514">

2. The Bridge Pattern separates the abstraction (Shape) from its implementation (e.g., drawing using different APIs).
<img width="518" alt="Screenshot 2024-12-06 at 3 59 00 PM" src="https://github.com/user-attachments/assets/fbea0374-a60d-4297-aa46-e03dcbc530f5">
<img width="476" alt="Screenshot 2024-12-06 at 3 59 16 PM" src="https://github.com/user-attachments/assets/89eb3efd-6d51-406c-a75f-b6f7c8984222">

3. The Composite Pattern organizes shapes into a tree structure, allowing individual shapes and groups to be treated uniformly.
<img width="415" alt="Screenshot 2024-12-06 at 3 59 50 PM" src="https://github.com/user-attachments/assets/791d69d3-8550-4c53-bdd9-467240392468">

4. The Decorator Pattern dynamically adds responsibilities to objects.
<img width="499" alt="Screenshot 2024-12-06 at 4 01 11 PM" src="https://github.com/user-attachments/assets/e497811f-efb7-41bb-b7f0-50faa59a8f9f">

5. The Facade Pattern provides a unified interface to a complex subsystem.
<img width="519" alt="Screenshot 2024-12-06 at 4 01 45 PM" src="https://github.com/user-attachments/assets/5ba8abb8-e409-4f52-b60f-1b597874a2d6">

6. The Flyweight Pattern minimizes memory usage by sharing objects.
<img width="596" alt="Screenshot 2024-12-06 at 4 02 16 PM" src="https://github.com/user-attachments/assets/f7856a98-c9eb-4580-8cde-5b507b63e16d">

7. The Proxy Pattern provides a placeholder object that controls access to another object.
<img width="480" alt="Screenshot 2024-12-06 at 4 02 51 PM" src="https://github.com/user-attachments/assets/473a42e2-a829-4fc6-b22f-e8f6d6b41542">


