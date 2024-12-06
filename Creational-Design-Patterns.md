**Creational design patterns** focus on the efficient and flexible creation of objects by abstracting the instantiation process. Doing this helps make a system independent of how its objects are created, composed, and represented. By encapsulating the logic of object creation into separate classes or methods, the code can be reused across various contexts. The 5 creational patterns are:

1) **Factory Method**: Provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created. This promotes flexibility and reduces coupling between client code and specific classes.

2) **Abstract Factory**: Provides an interface to create families of related or dependent objects without specifying their concrete classes. This pattern is useful for ensuring compatibility among objects in the same family while enabling reusability of the factory logic.

3) **Builder**: Separates the construction of a complex object from its representation, allowing the same construction process to produce different types or representations of objects. It is particularly useful when objects require numerous parameters or involve complex setup.

4) **Prototype**: Creates new objects by cloning existing instances (prototypes). This pattern is helpful when the cost of creating a new object from scratch is high or when object configurations are repetitive.

5) **Singleton**: Ensures that a class has only one instance and provides a global point of access to that instance. This is commonly used for shared resources like configuration managers, logging services, or database connections.

To demonstrate creational design patterns, let's start with a simple base code for managing notifications (e.g., Email and SMS). This basic implementation directly instantiates and manages Notification objects without any design patterns. We'll modify this base code using each creational pattern, showing how it transforms the code to provide flexibility, abstraction, and better control over object creation.

We begin with a simple Notification class that represents a generic notification. This class includes properties for the type of notification, recipient, and message, and a method to send the notification.
<img width="724" alt="Screenshot 2024-12-06 at 4 07 52 PM" src="https://github.com/user-attachments/assets/af2c0171-3a0b-4496-ab07-bf84544ff7ff">


1) The Factory Method lets subclasses decide which class to instantiate.
 <img width="468" alt="Screenshot 2024-11-26 at 3 33 20 PM" src="https://github.com/user-attachments/assets/fe7fdfe3-88d3-4edf-b0d0-f95b386bd46c">
<img width="534" alt="Screenshot 2024-11-26 at 3 33 53 PM" src="https://github.com/user-attachments/assets/41262df7-bfaa-4916-b8ad-1db1bf6dc71f">


2) Abstract Factory creates families of related objects without specifying their concrete classes.
<img width="538" alt="Screenshot 2024-11-26 at 3 36 51 PM" src="https://github.com/user-attachments/assets/5a72cac8-3d06-4753-a604-b7f6b5dfdb10">
<img width="514" alt="Screenshot 2024-11-26 at 3 37 13 PM" src="https://github.com/user-attachments/assets/42e40186-b197-48b3-a114-5180954d3c47">

3) The Builder Pattern constructs complex objects step-by-step.
<img width="692" alt="Screenshot 2024-11-26 at 3 41 04 PM" src="https://github.com/user-attachments/assets/94b6d72b-15e3-40bd-85a6-add58fc74505">
<img width="490" alt="Screenshot 2024-11-26 at 3 41 19 PM" src="https://github.com/user-attachments/assets/77618a4e-6203-44a5-b8a1-d13670e70648">

4) The Prototype Pattern creates new objects by cloning existing ones.
<img width="598" alt="Screenshot 2024-11-26 at 3 42 03 PM" src="https://github.com/user-attachments/assets/7f87c38f-0b7a-45bf-8c23-750e9f578d49">


5) The Singleton Pattern ensures only one instance of a class exists and provides a global access point.
<img width="696" alt="Screenshot 2024-11-26 at 3 42 41 PM" src="https://github.com/user-attachments/assets/ae7c241c-74c1-4533-b405-0bb6a2cb33d7">


