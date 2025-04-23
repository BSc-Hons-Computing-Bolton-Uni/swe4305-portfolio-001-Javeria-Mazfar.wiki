# 📖 **Research –** (15%)  

The research involves preparing a **comprehensive report** that explores the **core principles of object-oriented programming and design.** The objective is to gain a **thorough understanding** of these principles and their **practical applications** in the field of software development.  

| 🎯 **Learning Outcome** | 🖊️ **Description** |  
|----------------------|-----------------|  
| ✅ **LO1** | Summarise the basic principles of OO program design. |  

---

Object-oriented programming (OOP) is a paradigm that has significantly shaped modern software development. As stated by Kendal (2014), OOP involves creating intellectual objects that model real-world business problems. These objects encapsulate two key elements: the data associated with them, representing their state at any given time and their behavior, defining the actions they can perform. For example, in a banking system, objects such as a bank account, a bank customer and a bank manager can represent distinct components of the system.

However, Weisfeld (2008) highlights that while OOP has been around since the 1960s, its adoption was initially slowed by the prevalence of non-OOP legacy systems. These systems, though functional, often lacked the flexibility and modularity offered by OOP.

---
Structure of Object Oriented Programming:

Object-oriented programming contains various structures, known as the building blocks of OOP. As stated by Ghorpade and Wadkar (2023), OOP enhances modularity, reusability and maintainability in software systems.

1. Objects

An object is an instance of a class that encapsulates both state (attributes) and behavior (methods). Objects model real-world entities or abstract concepts. For example, a Car object may have attributes like color and model, and methods such as start and accelerate (Ghorpade and Wadkar, 2023). Objects are pivotal in OOP as they promote modularity and simplify debugging and maintenance.

2. Classes

A class serves as a blueprint for creating objects, defining their structure and behavior. According to Brusca (2022), classes allow for the creation of multiple objects with shared attributes and functionalities. For instance, a Car class might define attributes like color and engineType and methods such as drive and brake. Each object instantiated from this class inherits these characteristics.

3. Methods

Methods are functions defined within a class that describe the behaviors of an object. As highlighted by Raut (2020), methods operate on the data encapsulated within an object and are essential for implementing object interactions. For example, a Car class might include a method start() to initiate the car's engine.

4. Instances

An instance is a specific realization of a class. When a class is instantiated, memory is allocated for the object and its attributes are initialized. Brusca (2022) explains that instances are structurally identical to their class but hold unique data values. For example, two instances of the Car class may represent different cars with distinct colors and models.

---
Core Principles of Object-Oriented Programming (OOP)

Object-Oriented Programming (OOP) is founded on four core principles: 

1. Encapsulation

Encapsulation involves bundling data and the methods that operate on that data within a single unit, typically a class. This principle restricts direct access to some of an object's components, which is a means of preventing unintended interference and misuse. As stated by Saharawat (2023), encapsulation uses access specifiers like public, private, and protected to control access to the internal state of objects. For instance, in a BankAccount class, the balance can be kept private, and access to it can be controlled through public methods like Deposit and Withdraw. This ensures that the internal representation of the object is hidden from the outside, exposing only what is necessary for the object's use.

Similarly, Petkov (2018) explains that encapsulation ensures an object's internal state is shielded from external modification, promoting a controlled interaction through public methods. This design promotes a clear separation between an object's internal state and its external behavior, enhancing modularity and reducing complexity.

2. Abstraction

Abstraction focuses on exposing only the essential features of an object while hiding the complex implementation details. This principle simplifies interaction with complex systems by providing a clear interface. As per Saharawat (2023), abstraction allows users to interact with objects without needing to understand the intricate workings behind them. For example, when using a car, a driver interacts with controls like the steering wheel and pedals without needing to comprehend the engine's mechanics.

Petkov (2018) further illustrates abstraction by comparing it to using a coffee machine: users press buttons to make coffee without knowing the internal processes. This approach promotes simplicity and reduces the impact of changes in the internal implementation on the overall system.

3. Inheritance

Inheritance allows a new class, known as a subclass, to acquire the properties and behaviors of an existing class, referred to as a superclass. This mechanism promotes code reusability and establishes a hierarchical relationship between classes. According to Saharawat (2023), inheritance enables the creation of specialized classes that build upon the foundation of existing ones, facilitating the extension and maintenance of code.

Tykhomyrov (2006) discusses the "is-a" relationship inherent in inheritance, where a subclass represents a more specific type of its superclass. For instance, a Dog class can inherit from an Animal class, signifying that a dog "is an" animal. This relationship allows subclasses to override or extend the functionalities of their superclasses, providing flexibility and adaptability in code design.

4. Polymorphism

Polymorphism enables objects to be treated as instances of their parent class rather than their actual class. This principle allows for methods to behave differently based on the object that is invoking them. Saharawat (2023) notes that polymorphism can be achieved through method overloading, where multiple methods have the same name but different parameters, and method overriding, where a subclass provides a specific implementation of a method already defined in its superclass.

Tykhomyrov (2006) emphasizes that polymorphism allows for dynamic method invocation, where the call to an overridden method is resolved at runtime, enabling flexible and extensible code. This capability is fundamental in designing systems that can handle new, unforeseen situations gracefully.

---

SOLID Principles

The SOLID principles, introduced by Robert C. Martin, serve as foundational guidelines for creating robust and maintainable object-oriented software. The Single Responsibility Principle (SRP) dictates that a class should have only one reason to change, promoting cohesion. The Open-Closed Principle (OCP) suggests that software entities should be open for extension but closed for modification, enhancing flexibility. The Liskov Substitution Principle (LSP) requires that derived classes be substitutable for their base classes, ensuring consistency . The Interface Segregation Principle (ISP) advocates for creating specific interfaces rather than general-purpose ones, reducing unnecessary dependencies. Lastly, the Dependency Inversion Principle (DIP) emphasizes that high-level modules should not depend on low-level modules; both should depend on abstractions .

---

Design Patterns

Design patterns provide standardized solutions to common software design problems, facilitating code reuse and system scalability. The "Gang of Four" (GoF) cataloged 23 classic design patterns, categorized into creational, structural, and behavioral patterns . Creational patterns, like the Singleton and Factory, deal with object creation mechanisms. Structural patterns, such as Adapter and Composite, focus on class and object composition. Behavioral patterns, including Observer and Strategy, concentrate on object interaction and responsibility distribution . Implementing these patterns can lead to more maintainable and adaptable codebases.​



---
Bibliography

Kendal, S., 2014. Object-Oriented Programming Using Java. 1st ed. [online] bookboon.com. ISBN 978-87-7681-501-1. Available at: https://bookboon.com/ [Accessed 23 April 2025].

Weisfeld, M., 2008. The Object-Oriented Thought Process. 3rd ed. United States: Library of Congress Cataloging-in-Publication Data.

https://www.ijnrd.org/papers/IJNRD2409250.pdf

https://link.springer.com/chapter/10.1007/978-1-4842-8951-8_7

https://www.irjet.net/archives/V7/i10/IRJET-V7I10247.pdf 

Petkov, A. (2018). How to explain object-oriented programming concepts to a 6-year-old. freeCodeCamp. Available at: https://www.freecodecamp.org/news/object-oriented-programming-concepts-21bb035f7260/

Saharawat, V. (2023). OOP Principles: 4 Principles of Object Oriented Programming. PW Skills. Available at: https://pwskills.com/blog/oop-principles-4-principles-of-object-oriented-programming/

Tykhomyrov, O. (2006). Object Oriented Programming Principles. ICTP. Available at: https://indico.ictp.it/event/a05231/session/11/contribution/8/material/0/0.pdf

BMC Software. (2024). SOLID Principles in Object Oriented Design. Available at: https://www.bmc.com/blogs/solid-design-principles/

DigitalOcean. (2024). SOLID: The First 5 Principles of Object Oriented Design. Available at: https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design

Coursera. (2025). Gang of Four Design Patterns - A Guide to Object-Oriented Design. Available at: https://www.coursera.org/articles/gang-of-four-design-patterns

GeeksforGeeks. (2025). Software Design Patterns Tutorial. Available at: https://www.geeksforgeeks.org/software-design-patterns/
