# 📖 **Research –** (15%)  

The research involves preparing a **comprehensive report** that explores the **core principles of object-oriented programming and design.** The objective is to gain a **thorough understanding** of these principles and their **practical applications** in the field of software development.  

| 🎯 **Learning Outcome** | 🖊️ **Description** |  
|----------------------|-----------------|  
| ✅ **LO1** | Summarise the basic principles of OO program design. |  

---

## 🧠 Introduction  

Object-oriented programming (OOP) is a paradigm that has significantly shaped modern software development. As stated by **Kendal (2014)**, OOP involves creating intellectual objects that model real-world business problems. These objects encapsulate two key elements:  

- **Data**, representing their state at any given time  
- **Behavior**, defining the actions they can perform  

For example, in a banking system, objects such as a bank account, a bank customer and a bank manager can represent distinct components of the system. 

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d33c46d6-1ada-4ecb-9137-c0bfdab3da51" alt="Download" width="300"><br>
      <em><strong>Figure 1:</strong> Object-Oriented Programming.<br>
      Source: <a href="https://medium.com/@satishlokhande5674/object-oriented-programming-f1a9660c04b8">Medium</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e6e3afc7-5a53-40bd-8434-1f15da563f2f" alt="Unnamed" width="400"><br>
      <em><strong>Figure 2:</strong> Pillars of Object-Oriented Programming.<br>
      Source: <a href="https://blog.devgenius.io/object-oriented-programming-f0107bf139c8">DevGenius</a></em>
    </td>
  </tr>
</table>


As shown in **Figure 2**, the pillars of OOP include **abstraction, encapsulation, inheritance, and polymorphism**.
However, **Weisfeld (2008)** highlights that while OOP has been around since the 1960s, its adoption was initially slowed by the prevalence of non-OOP legacy systems. These systems, though functional, often lacked the flexibility and modularity offered by OOP.

---

## <img src="https://github.com/user-attachments/assets/062bd67b-8b92-45cd-9610-572ab0db6fbe" alt="9677982" width="40" style="margin-right: 30px;"> Structure of Object-Oriented Programming

Object-oriented programming contains various structures, known as the building blocks of OOP. As stated by Ghorpade and Wadkar (2023), OOP enhances **modularity**, **reusability** and **maintainability** in software systems. As shown in **Figure 3**, OOP concepts in Java illustrate how real-world entities, such as a human, can be represented through **classes, objects, properties and methods**. Similarly, **Figure 4** visually summarizes OOP principles using a structured model, reinforcing key concepts like **abstraction, encapsulation, inheritance and polymorphism**.

<table>


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f3e6e2de-03b0-481b-aa27-29eac0e24910" alt="OOP Concepts Java Diagram" width="400"><br>
      <em><strong>Figure 3:</strong> Object-Oriented Programming Concepts in Java.<br>
      Source: <a href="https://www.shiksha.com/online-courses/articles/oops-concepts-in-java/">Shiksha</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/981bf421-6c3a-4372-abad-74b14ab65957" alt="OOP Principles Visual Summary" width="400"><br>
      <em><strong>Figure 4:</strong> Summary of Object-Oriented Programming Principles.<br>
      Source: <a href="https://www.linkedin.com/posts/waqarullah%E2%9C%85_oop-coding-objectorientedprogramming-activity-7239671124207251456-cWr-">LinkedIn</a></em>
    </td>
  </tr>
</table>




### 1️⃣ Objects  
An **object** is an instance of a class that encapsulates both **state** (attributes) and **behavior** (methods). Objects model real-world entities or abstract concepts. For example, a **Car object** may have attributes like **color** and **model**, and methods such as **start** and **accelerate** (Ghorpade and Wadkar, 2023). **Objects** are pivotal in OOP as they promote **modularity** and simplify **debugging** and **maintenance**. 
As shown in **Figure 5**, an object in OOP consists of attributes (such as brand and specifications) and behaviors (such as calling or texting, in the case of a smartphone example). This encapsulation of data and actions is a key principle of object-oriented design. Additionally, **Figure 6** highlights that an object is always an **instance of a class**, reinforcing the core structure of OOP, where classes define templates that objects instantiate.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/81d52a4d-fd7a-4733-99fc-4b8705f3855f" alt="Class and Object Concept in OOP" width="400"><br>
      <em><strong>Figure 5:</strong> Illustration of Object in OOP.<br>
      Source: <a href="https://www.enjoyalgorithms.com/blog/classe-and-object-in-oops/">EnjoyAlgorithms</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/cfb22d94-f1fe-4bc4-ab8f-5e6e3c1bc012" alt="Object as Instance of Class" width="400"><br>
      <em><strong>Figure 6:</strong> Object as an Instance of a Class.<br>
      Source: <a href="https://bparanj.gitbooks.io/ruby-basics/content/third_chapter.html">GitBook: Ruby Basics</a></em>
    </td>
  </tr>
</table>


### 2️⃣ Classes  
A **class** serves as a blueprint for creating objects, defining their **structure** and **behavior**. According to Brusca (2022), **classes** allow for the creation of multiple objects with shared **attributes** and **functionalities**. For instance, a **Car class** might define attributes like **color** and **engineType** and methods such as **drive** and **brake**. Each **object** instantiated from this class inherits these characteristics. 

As shown in **Figure 7**, inheritance plays a key role in class-based programming. The diagram highlights how a **parent class (Animal)** can pass attributes and behaviors down to its **child classes (Dog, Cat and Cow)** in Java. This demonstrates one of the fundamental principles of OOP: allowing objects to share and extend characteristics efficiently. Additionally, **Figure 8** illustrates how a **class structure** works in OOP using PHP, where multiple **objects (Audi, BMW, Bugatti)** are created from a **Car class**. Each object has different attributes, such as **price and color**, but they all share the underlying structure defined by the class. This representation reinforces the modular and reusable nature of OOP.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/6db65849-37c5-4b7a-aea4-05a34e66bd37" alt="Inheritance in Java OOP" width="400"><br>
      <em><strong>Figure 7:</strong> Visualization of Inheritance Using Java Classes.<br>
      Source: <a href="https://levelup.gitconnected.com/java-classes-and-objects-a312db4bc785">LevelUp on GitConnected</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0c6ea1e3-ec2c-41ac-b435-5757833b5b8d" alt="Class Concept in OOP using PHP" width="400"><br>
      <em><strong>Figure 8:</strong> Representation of a Class in OOP.<br>
      Source: <a href="https://www.freeonlinetest.in/tutorials/class-in-oops/">FreeOnlineTest Tutorials</a></em>
    </td>
  </tr>
</table>


### 3️⃣ Methods  
**Methods** are functions defined within a class that describe the **behaviors** of an object. As highlighted by Raut (2020), **methods** operate on the **data** encapsulated within an object and are essential for implementing **object interactions**. For example, a **Car class** might include a method **start** to initiate the car's **engine**.


As shown in **Figure 9**, methods are defined within a class and describe specific actions an object can perform. In this diagram, different objects like a **person** or **car** are associated with methods such as **waving, driving, and standing**, illustrating how objects execute behaviors within a system. 

Additionally, **Figure 10** visually represents the relationship between an **object, property, and method** in OOP. The diagram shows that an **object** contains **properties** (attributes that define its state) and **methods** (actions the object can perform). This structure reinforces the connection between objects and their defined functionalities in an object-oriented system.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/ca205e02-86a3-46f5-834e-7e7a4ce7aa14" alt="Method Example in OOP" width="300"><br>
      <em><strong>Figure 9:</strong> Method Defined Inside a Class in OOP.<br>
      Source: <a href="https://www.google.com/search?q=oop+method+class+example">Google Image Search</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e79eae8a-7fd3-44a9-9274-c5ad1e8afed6" alt="Object Property Method Diagram" width="300"><br>
      <em><strong>Figure 10:</strong> Relationship Between Object, Property and Method.<br>
      Source: <a href="https://medium.com/@jordanIrabor/oops-here-comes-the-oop-26b103be2d83">Medium</a></em>
    </td>
  </tr>
</table>



### 4️⃣ Instances  
An **instance** is a specific realization of a class. When a class is instantiated, memory is allocated for the **object** and its attributes are initialized. Brusca (2022) explains that **instances** are structurally identical to their **class** but hold unique **data values**. For example, two **instances** of the **Car class** may represent different cars with distinct **colors** and **models**.

As shown in **Figure 11**, the relationship between **classes and instances** demonstrates how objects are derived from a class. Each instance retains the structure defined by its class but stores distinct values for attributes such as **name, age, and role** in the example provided. 

Additionally, **Figure 12** illustrates the **creation of instances in C++ OOP**, emphasizing how different objects are instantiated from the same class definition. The diagram reinforces the idea that while **objects share the same structure**, they each carry unique **properties and behaviors**, depending on their initialization.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/14629bf3-c453-4eb2-a4ce-52daa8ddb971" alt="OOP Classes and Instances Diagram" width="400"><br>
      <em><strong>Figure 11:</strong> Relationship Between Classes and Instances in OOP.<br>
      Source: <a href="https://www.google.com/search?q=oop+classes+instances+diagram">Google Image Search</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/fe30b3a2-1604-4e39-ba68-5e1d3dee00cd" alt="OOP Instances in C++ Example" width="400"><br>
      <em><strong>Figure 12:</strong> Instance Creation in Object-Oriented Programming.<br>
      Source: <a href="https://www3.ntu.edu.sg/home/ehchua/programming/cpp/cp3_OOP.html">NTU: C++ OOP Tutorial</a></em>
    </td>
  </tr>
</table>


---

## 💡 Core Principles of Object-Oriented Programming (OOP)

Object-Oriented Programming (OOP) is founded on four core principles:
 
### 1️⃣ Encapsulation  

**Encapsulation** involves bundling **data** and the **methods** that operate on that data within a single unit, typically a **class**. This principle restricts direct access to some of an object's components, which is a means of preventing unintended interference and misuse. As stated by **Saharawat (2023)**, encapsulation uses **access specifiers** like **public**, **private** and **protected** to control access to the internal state of objects. For instance, in a **BankAccount class**, the **balance** can be kept **private** and access to it can be controlled through **public methods** like **Deposit** and **Withdraw**. This ensures that the internal representation of the object is hidden from the outside, exposing only what is necessary for the object's use.

As shown in **Figure 13**, encapsulation ensures that an object's **internal state** remains hidden while only exposing necessary functionalities. **Figure 14** demonstrates encapsulation in JavaScript, showcasing how getter and setter methods restrict direct modification of private data.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/6fd9f3ce-6337-4cbc-acd3-447b0686088a" alt="Encapsulation Overview Diagram" width="400"><br>
      <em><strong>Figure 13:</strong> Visual Introduction to Encapsulation.<br>
      Source: <a href="https://www.linkedin.com/posts/dilshan-dekumpitiya-2a57a0183_introduction-of-encapsulation-oop-object-activity-7095072469257973761-yY5Y">LinkedIn Post by Dilshan Dekumpitiya</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0aef32e9-8a1c-47c9-a91f-171cdca355ea" alt="JavaScript Encapsulation Example" width="400"><br>
      <em><strong>Figure 14:</strong> Example of Encapsulation.<br>
      Source: <a href="https://viktor-kukurba.medium.com/object-oriented-programming-in-javascript-4-encapsulation-4f9165cd26f9">Medium: Viktor Kukurba</a></em>
    </td>
  </tr>
</table>



Similarly, **Petkov (2018)** explains that encapsulation ensures an object's **internal state** is shielded from external modification, promoting a controlled interaction through **public methods**. This design promotes a clear separation between an object's **internal state** and its **external behavior**, enhancing **modularity** and reducing **complexity**.

### 2️⃣ Abstraction  

**Abstraction** focuses on exposing only the **essential features** of an object while hiding the complex **implementation details**. This principle simplifies interaction with complex systems by providing a clear **interface**. As per **Saharawat (2023)**, abstraction allows users to interact with objects without needing to understand the intricate workings behind them. For example, when using a **car**, a driver interacts with controls like the **steering wheel** and **pedals** without needing to comprehend the **engine's mechanics**.

As shown in **Figure 15**, abstraction ensures that only relevant details of an object are visible to the user, keeping implementation hidden. **Figure 16** further illustrates abstraction in object-oriented programming, highlighting how an interface presents essential functionality while concealing technical details.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/beea6ab6-591c-46e7-90d5-247bf86a243c" alt="Characteristics of Object-Oriented Programming" width="400"><br>
      <em><strong>Figure 15:</strong> Abstraction example explained.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&cs=0&udm=48&si=APYL9btjK_SNHmRaLFZVMyGWr-LxT8rQIr8yewLrph5b0QvV687i4otOMPkih6w3Y8GPY-maDUaze__uHYe2X44n5eCIDi2W7rZyuKfO2NDZJQn1hoE1M-7hn-J7hX01GESnFnfGvQxK8uZR63_UjbnJGRk2F-d4hHGkGDXjKkgHbOnYoXBwqqZOnypr53Jh5YD7MV4S4taI">Google Images Source</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/04b1ccdc-ac90-4bea-b675-6e1bcb07be4e" alt="Abstraction Diagram in OOP" width="400"><br>
      <em><strong>Figure 16:</strong> Illustration of Abstraction in Object-Oriented Programming.<br>
      Source: <a href="https://medium.com/@abhaykumars/unraveling-the-power-of-abstraction-a-deep-dive-into-simplifying-complexity-9979bcb03ebb">Medium: Abhay Kumars</a></em>
    </td>
  </tr>
</table>



**Petkov (2018)** further illustrates abstraction by comparing it to using a **coffee machine**: users press buttons to make coffee without knowing the **internal processes**. This approach promotes **simplicity** and reduces the impact of changes in the **internal implementation** on the overall system.

### 3️⃣ Inheritance  

**Inheritance** allows a new class, known as a **subclass**, to acquire the **properties** and **behaviors** of an existing class, referred to as a **superclass**. This mechanism promotes **code reusability** and establishes a hierarchical relationship between classes. According to **Saharawat (2023)**, inheritance enables the creation of **specialized classes** that build upon the foundation of existing ones, facilitating the **extension** and **maintenance** of code.

As shown in **Figure 17**, inheritance allows subclasses to derive attributes and methods from their parent class, ensuring consistency while enabling specialization. **Figure 18** further illustrates how subclasses extend the properties of a superclass, reinforcing the hierarchical structure in object-oriented programming.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d6868cfc-2102-4354-a598-7a9fd51c2913" alt="Encapsulation Principle Diagram" width="400"><br>
      <em><strong>Figure 17:</strong> Visual Explanation of inheritence in OOP.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9buGmpQYpE6338c1FuRm_huDhoS-SW7UwUk0c_FqJnHYAdXy75cy21r0nXDWc0BvJ8zApY0o1SUiCU17p9rAo1-3yzof0qhmnZZkPaa3Kw0RrvFh-F79R5uvCEMKOfqQzaznO4mIy_dZ1D-5WbP2RFEIinBI6Sekfqjs9A_UPRJ5Sx_sh9qmosQiqhQRv-M2JUB5_tFP">Google Images Source</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/3e1e62e9-e9b7-4291-a82b-c9fac9c8686e" alt="Encapsulation and Access Control in OOP" width="400"><br>
      <em><strong>Figure 18:</strong> Illustration of how inheritence works.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9buGmpQYpE6338c1FuRm_huDhoS-SW7UwUk0c_FqJnHYAdXy75cy21r0nXDWc0BvJ8zEDuhIoIEHSgrglm7pY3VPkc2wFCfanzhxxeH6Jz49GyW3_qCcRSkGyNuHupu2PpZOKVUHejhjy0jxl5iUpoKFE5sFv8E8AqHS41_xw23c7n98A-6pQqezAJtA8MgaXBz0oyof">Google Images Source</a></em>
    </td>
  </tr>
</table>



**Tykhomyrov (2006)** discusses the "**is-a**" relationship inherent in inheritance, where a **subclass** represents a more specific type of its **superclass**. For instance, a **Dog class** can inherit from an **Animal class**, signifying that a **dog "is an" animal**. This relationship allows subclasses to **override** or **extend** the functionalities of their **superclasses**, providing **flexibility** and **adaptability** in code design.

### 4️⃣ Polymorphism  

**Polymorphism** enables objects to be treated as instances of their **parent class** rather than their **actual class**. This principle allows for methods to behave differently based on the **object** that is invoking them. **Saharawat (2023)** notes that polymorphism can be achieved through **method overloading**, where multiple methods have the **same name** but **different parameters** and **method overriding**, where a **subclass** provides a specific implementation of a method already defined in its **superclass**.

As shown in **Figure 19**, polymorphism ensures that different objects can execute the same method in their own way, allowing flexible code execution. **Figure 20** further demonstrates how polymorphism is implemented in OOP, highlighting method overriding in Java.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f75e1fa6-4d3d-482a-a899-6951df73a220" alt="Why Java is not 100% OOP - Comparison" width="400"><br>
      <em><strong>Figure 19:</strong> What polymorphism is.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9buGmpQYpE6338c1FuRm_huDhoS-SW7UwUk0c_FqJnHYAdXy75cy21r0nXDWc0BvJ8wP5bjRmWPgZiF7RBFWOUiAe6iCRYtY4XJm2kHN40nVLiQmvyPTJy6AoRY-8ZzBL9LlMdmKD0GwBQwKPAzDkxioAASwSVm2-OwzrYAbZPVzdVHbYFR-tDFu4yGP0xRP-3jnxdgg">Google Images Source</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5f6d52eb-82ae-4988-a052-586265b1e26a" alt="Java Not Fully OOP Explained" width="400"><br>
      <em><strong>Figure 20:</strong> Polymorphism example in OOP.<br>
      Source: <a href="https://www.scaler.com/topics/why-java-is-not-100-object-oriented/">Scaler.com</a></em>
    </td>
  </tr>
</table>



**Tykhomyrov (2006)** emphasizes that polymorphism allows for **dynamic method invocation**, where the call to an overridden method is resolved at **runtime**, enabling **flexible** and **extensible** code. This capability is fundamental in designing systems that can handle new, unforeseen situations gracefully.

---

### 🧱 SOLID Principles

The **SOLID principles**, introduced by software engineer **Robert C. Martin** (often referred to as "Uncle Bob"), serve as foundational guidelines for designing robust, maintainable and scalable object-oriented software systems. These five principles help developers write code that is easier to manage, test and expand over time.


As shown in **Figure 21**, SOLID principles enhance software architecture by enforcing modularity and reducing dependencies. **Figure 22** further illustrates the breakdown of the acronym, highlighting concepts like **Single Responsibility, Open/Closed, and Dependency Inversion**, which ensure flexible code design.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/50a14cdf-b3a2-4eeb-99b8-90c7bfcde7bb" alt="SOLID Principles Overview" width="400"><br>
      <em><strong>Figure 21:</strong> SOLID principles in object-oriented design.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9btjK_SNHmRaLFZVMyGWr-LxT8rQIr8yewLrph5b0QvV687i4otOMPkih6w3Y8GPY-kNNI3Vc4yxs1obaPZIB9bxSQ3_dPiIdMWDz11lZmPtDKykfGbDrC7owqkdQNdmGsvKVDBojrn-tXjMFWTgxg0aFWzLrzMiUwmRp-f0ALE3TPoLk8ZbG5RRy0kFjiIhsi9sb_xb">Google Images Source</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/2a1606cd-e08a-46a4-8f5a-1d8eab90f259" alt="SOLID Acronym Illustrated" width="400"><br>
      <em><strong>Figure 22:</strong> Illustrated explanation of SOLID acronym.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9btjK_SNHmRaLFZVMyGWr-LxT8rQIr8yewLrph5b0QvV687i4otOMPkih6w3Y8GPY-mcqpq-OYFtfO4V906-z4MDUIa9WoTu5o3Kke-534Og_UDerM4fmx0AqCujU0l27y-Xnxsi28JTpB3o_TW0jxnDrdVIqtMR8EQTGw63YuTsdo8hVLTY_dhyBCD_366TH4duB0Vc">Google Images Source</a></em>
    </td>
  </tr>
</table>



### 1️⃣ Single Responsibility Principle (SRP)  
A class should have only one reason to change, meaning it should have only one job or responsibility. This principle promotes **cohesion** and makes the system easier to maintain and debug.

### 2️⃣ Open-Closed Principle (OCP)  
Software entities such as classes, modules, and functions should be **open for extension** but **closed for modification**. This encourages the use of **inheritance and interfaces** to add new behaviors without altering existing code, minimizing the risk of introducing bugs.

### 3️⃣ Liskov Substitution Principle (LSP)  
Objects of a superclass should be replaceable with objects of a subclass without altering the correctness of the program. This principle ensures that derived classes behave consistently with the expectations set by their base classes, preserving **polymorphic behavior**.

### 4️⃣ Interface Segregation Principle (ISP)  
Clients should not be forced to depend on interfaces they do not use. Instead of creating one large interface, developers should break it down into smaller, more **specific interfaces**. This reduces **unnecessary dependencies** and increases modularity.

### 5️⃣ Dependency Inversion Principle (DIP)  
High-level modules should not depend on low-level modules. Both should depend on **abstractions** (e.g., interfaces). This promotes **loose coupling** and makes the system more resilient to change, improving testability and scalability.

Together, these principles help structure software that is not only functional but also clean, modular, and resilient to future changes—an essential aspect of long-term software success.

---

### 🧩 Design Patterns

**Design patterns** provide standardized solutions to common software design problems, facilitating **code reuse** and **system scalability**. The "Gang of Four" (**GoF**) cataloged **23 classic design patterns**, which are categorized into **creational**, **structural** and **behavioral** patterns. **Creational patterns**, such as the **Singleton** and **Factory**, focus on **object creation mechanisms**. **Structural patterns**, like **Adapter** and **Composite**, emphasize **class and object composition**. **Behavioral patterns**, including **Observer** and **Strategy**, address **object interaction** and **responsibility distribution**. By implementing these patterns, developers can create codebases that are more **maintainable**, **adaptable** and resilient to change.

As shown in **Figure 23**, design patterns help streamline software architecture by offering reusable solutions. **Figure 24** further classifies these patterns, detailing how they contribute to flexibility and maintainability in software development.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/608d8d3d-5e9f-48ee-b351-41fdcdce1a93" alt="Design Types Diagram" width="300"><br>
      <em><strong>Figure 23:</strong> Diagram representing patterns of software design.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9btjK_SNHmRaLFZVMyGWr-LxT8rQIr8yewLrph5b0QvV687i4otOMPkih6w3Y8GPY-keZgV5R_k-tYeq8rtQGk6aUd1QUSTUvXLVZgaXLq2dx5l9LR-ptadUGZrkQ9uGFtXBU6LcacLkb142_BMqC2JmPpSTDgh2e74ZOToCh9AH5TrAIdZi67iemkTj-wfvs84qe_fj">Google Images Source</a></em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0d045852-a57b-4497-a9dd-eebe1f4b4319" alt="Types of Design Patterns" width="400"><br>
      <em><strong>Figure 24:</strong> Classification of design patterns.<br>
      Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&cs=0&udm=48&si=APYL9buGmpQYpE6338c1FuRm_huDhoS-SW7UwUk0c_FqJnHYAdXy75cy21r0nXDWc0BvJ8wsdn7XttmtjxZdHL_ZEWR_oQkcnrlhM4H_gn4-qTujiuClGYWEVSF8Vk9wsPct30NJw1HJ5rwtDnZGA3eljZayHwAt-i6UhQJQgflN4lwhuRX5Z6c1dZgIsxl70j0Z2PNgzb6k">Google Images Source</a></em>
    </td>
  </tr>
</table>


---

##  🖥️ Practical Applications in Software Development

### 1️⃣ Microsoft Office Suite  
📄 As stated by Noob to Master (n.d.), Microsoft Office applications such as **Word** and **Excel** implement OOP principles by treating documents and functionalities as objects. This modular approach allows developers to extend functionality using macros, promoting maintainability and reuse.

### 2️⃣ Android Operating System  
📱 Android development, primarily in **Java** and **Kotlin**, applies OOP by structuring activities, services and components as objects. This facilitates modularity and allows code reuse across millions of devices (Noob to Master, n.d.).

### 3️⃣ Unity 3D Game Engine  
🎮 Unity uses OOP to model game entities (e.g., characters, obstacles) as objects with their own methods and attributes. As discussed by Noob to Master (n.d.), this supports **polymorphism** and **encapsulation**, allowing game logic to be more reusable and scalable.

### 4️⃣ Django Web Framework  
🌐 As observed by Noob to Master (n.d.), Django adopts OOP by defining models as classes that map to database tables. This design abstracts SQL logic into object manipulations, simplifying backend development and encouraging clean, maintainable code.

### 5️⃣ ERP Systems in Manufacturing  
🏭 EnableGeek (n.d.) illustrates that **ERP systems**, widely used in manufacturing, implement OOP to represent business entities like orders and products as objects. This object-based architecture improves extensibility and integration between different modules.

### 6️⃣ Online Banking Platforms  
🏦 According to Vollcom Digital (n.d.), banking software models accounts, transactions and users using OOP classes. This enhances security and consistency while supporting scalable transaction handling.

### 7️⃣ E-commerce Platforms  
🛒 E-commerce systems like **Shopify** and **Magento** rely on OOP to define reusable object classes for products, users, carts and payments. As noted by Noob to Master (n.d.), this design supports easy feature updates, customization and plugin development.

### 8️⃣ CRM Software (e.g., Salesforce)  
📊 Salesforce’s **CRM structure** is built on OOP concepts where leads, contacts and opportunities are object instances. This structure, as explained by Noob to Master (n.d.), allows businesses to customize and scale their systems efficiently.

---

## 🚧 Challenges and Limitations

### 🎓 Steep Learning Curve  
OOP can be challenging for beginners. Misunderstanding key concepts like **inheritance** and **encapsulation** often leads to poorly structured code (Noob to Master, n.d.).

### ⚙️ Performance Overhead  
Object creation and features like **polymorphism** can introduce runtime overhead, potentially impacting performance in time-sensitive or resource-constrained applications (Noob to Master, n.d.).

### 🔗 Complexity in Large Systems  
Managing interdependent classes and relationships in large-scale OOP systems becomes increasingly difficult, resulting in higher maintenance costs (Noob to Master, n.d.).

### 🔄 Incompatibility with Functional Paradigms  
OOP’s focus on **mutable state** and **object identity** may conflict with functional programming's emphasis on immutability and pure functions, making hybrid approaches more complex (Noob to Master, n.d.).

---

## 🏁 Conclusion 

Object-oriented programming (OOP) plays a vital role in developing scalable and maintainable software. Its principles—**encapsulation**, **abstraction**, **inheritance** and **polymorphism** promote modularity and reusability. With **SOLID principles** and **design patterns**, OOP becomes more structured and adaptable to change.

As shown in real-world applications like **Android**, **Unity** and **Salesforce**, OOP enhances flexibility and efficiency. However, challenges such as **steep learning curves** and **performance trade-offs** must be considered. Understanding OOP remains essential as technologies evolve to ensure software systems are robust.

As shown in **Figure 25**, OOP enhances flexibility and efficiency across real-world applications like **Android, Unity, and Salesforce**. However, challenges such as **steep learning curves** and **performance trade-offs** must be considered. Understanding OOP remains essential as technologies evolve to ensure software systems remain robust.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d35d85d0-4e37-4689-b2b1-5b435113fd11" alt="Image Example" width="600"><br>
  <em><strong>Figure 25:</strong> Illustration of concept or principles of OOP.<br>
  Source: <a href="https://www.google.com/search?sca_esv=bf58db3f14c3f703&lns_surface=26&biw=1536&bih=730&hl=en-GB&udm=48&si=APYL9buGmpQYpE6338c1FuRm_huDhoS-SW7UwUk0c_FqJnHYAdXy75cy21r0nXDWc0BvJ8ygLpkgMZel3habCsYMHojP4jd6S1qNLoblpawPwa5jhXoNRC6o4bsCps2oK6MjHBj5QxQw-MfzFmc8jOnwr9i0m0ZJT101KeOBrAWvrg4JSlmED1hCdd13UhxMkBJOhQaKPOVS">Google Images Source</a></em>
</p>



---

## 📚 Bibliography

- 🎯 Kendal, S., 2014. Object-Oriented Programming Using Java. 1st ed. [online] bookboon.com. ISBN 978-87-7681-501-1. Available at: https://bookboon.com/ [Accessed 23 April 2025].

- 🎯 Weisfeld, M., 2008. The Object-Oriented Thought Process. 3rd ed. United States: Library of Congress Cataloging-in-Publication Data.

- 🎯 Ghorpade, A.R. and Wadkar, S.P., 2024. Object Oriented Programming – Core Concepts, Advantages and Applications. International Journal of Novel Research and Development (IJNRD), 9(9), pp. 226–231. Available at: https://www.ijnrd.org/papers/IJNRD2409250.pdf [Accessed 23 Apr. 2025].

- 🎯 Raut, S.S., 2023. Core Java: Volume II – Advanced Features. In: S.S. Raut, ed. Mastering Java Through Projects. 1st ed. Berkeley, CA: Apress, pp. 147–174. Available at: https://link.springer.com/chapter/10.1007/978-1-4842-8951-8_7 [Accessed 23 Apr. 2025].

- 🎯 Brusca, J., 2020. A Study on Object Oriented Programming Concepts and Real Time Applications. International Research Journal of Engineering and Technology (IRJET), 7(10), pp. 823–825. Available at: https://www.irjet.net/archives/V7/i10/IRJET-V7I10247.pdf [Accessed 23 Apr. 2025].

- 🎯 Petkov, A. (2018). How to explain object-oriented programming concepts to a 6-year-old. freeCodeCamp. Available at: https://www.freecodecamp.org/news/object-oriented-programming-concepts-21bb035f7260/

- 🎯 Saharawat, V. (2023). OOP Principles: 4 Principles of Object Oriented Programming. PW Skills. Available at: https://pwskills.com/blog/oop-principles-4-principles-of-object-oriented-programming/

- 🎯 Tykhomyrov, O. (2006). Object Oriented Programming Principles. ICTP. Available at: https://indico.ictp.it/event/a05231/session/11/contribution/8/material/0/0.pdf

- 🎯 BMC Software. (2024). SOLID Principles in Object Oriented Design. Available at: https://www.bmc.com/blogs/solid-design-principles/

- 🎯 DigitalOcean. (2024). SOLID: The First 5 Principles of Object Oriented Design. Available at: https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design

- 🎯 Coursera. (2025). Gang of Four Design Patterns - A Guide to Object-Oriented Design. Available at: https://www.coursera.org/articles/gang-of-four-design-patterns

- 🎯 GeeksforGeeks. (2025). Software Design Patterns Tutorial. Available at: https://www.geeksforgeeks.org/software-design-patterns/

- 🎯 EnableGeek. (n.d.) Real-World Applications of Object-Oriented Programming: Case Studies. Available at: https://www.enablegeek.com/blog/real-world-applications-of-object-oriented-programming-case-studies/ [Accessed 23 Apr. 2025].

- 🎯 Noob to Master. (n.d.) Analyzing and Studying Real-World Applications that Effectively Utilize OOP. Available at: https://noobtomaster.com/oop-deep-dive/analyzing-and-studying-real-world-applications-that-effectively-utilize-oop/ [Accessed 23 Apr. 2025].

- 🎯 Vollcom Digital. (n.d.) The Power of Object Oriented Programming. Available at: https://www.vollcom-digital.com/blog/software-development/the-power-of-object-oriented-programming/ [Accessed 23 Apr. 2025].