**Creational design patterns** focus on the efficient and flexible creation of objects by abstracting the instantiation process. Doing this helps make a system independent of how its objects are created, composed, and represented. By encapsulating the logic of object creation into separate classes or methods, the code can be reused across various contexts. The 5 creational patterns are:

1) **Factory Method**: Provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created. This promotes flexibility and reduces coupling between client code and specific classes.

2) **Abstract Factory**: Provides an interface to create families of related or dependent objects without specifying their concrete classes. This pattern is useful for ensuring compatibility among objects in the same family while enabling reusability of the factory logic.

3) **Builder**: Separates the construction of a complex object from its representation, allowing the same construction process to produce different types or representations of objects. It is particularly useful when objects require numerous parameters or involve complex setup.

4) **Prototype**: Creates new objects by cloning existing instances (prototypes). This pattern is helpful when the cost of creating a new object from scratch is high or when object configurations are repetitive.

5) **Singleton**: Ensures that a class has only one instance and provides a global point of access to that instance. This is commonly used for shared resources like configuration managers, logging services, or database connections.

To demonstrate these methods, here are some simple examples of each pattern creating a "notification" object:

1) The Factory Method lets subclasses decide which class to instantiate.
 <img width="468" alt="Screenshot 2024-11-26 at 3 33 20 PM" src="https://github.com/user-attachments/assets/fe7fdfe3-88d3-4edf-b0d0-f95b386bd46c">
<img width="534" alt="Screenshot 2024-11-26 at 3 33 53 PM" src="https://github.com/user-attachments/assets/41262df7-bfaa-4916-b8ad-1db1bf6dc71f">


2) Abstract Factory creates families of related objects without specifying their concrete classes.
<img width="538" alt="Screenshot 2024-11-26 at 3 36 51 PM" src="https://github.com/user-attachments/assets/5a72cac8-3d06-4753-a604-b7f6b5dfdb10">
<img width="514" alt="Screenshot 2024-11-26 at 3 37 13 PM" src="https://github.com/user-attachments/assets/42e40186-b197-48b3-a114-5180954d3c47">



