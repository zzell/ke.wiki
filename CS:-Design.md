## OOP
- Inheritance vs Composition\
  (different lifecycles; embedding rather than extending; no `super`)
- Polymorphism (multiple implementations of single interface)
- Encapsulation (access control)

## Design Principles

- KISS - keep it simple, stupid
- DRY - don't repeat yourself
- YAGNI - you're not gonna need it

- Inversion of Control (IoC) is a generic term meaning that rather than having the application 
call the implementations provided by a library (also know as toolkit), a framework calls 
the implementations provided by the application. The term Inversion of Control originally 
meant any sort of programming style where an overall framework or run-time controlled the program flow.

- Dependency Injection (DI) is a form of IoC, where implementations passed into an object 
through constructors/setters/service lookups, which the object will 'depend' on in order to behave correctly.

- Robustness principle https://en.m.wikipedia.org/wiki/Robustness_principle

### Coupling / Cohesion
- Coupling - Strength of the relationships between modules. The lower the better.
To change one module changes in different one are required.
- Cohesion - Strength of the relationships **within** a module or class. Low cohesion 
would mean that the class does a great variety of actions - it is broad, unfocused on 
what it should do. High cohesion means that the class is focused on what it should be 
doing, i.e. only methods relating to the intention of the class. The higher the better.

### SOLID
#### SRP: The Single Responsibility Principle
One class should solve only one problem. \
"A module should have one, and only one, reason to change."

#### OCP: The Open Closed Principle (TODO)
- A software artifact should be open for extension but closed for modification.
- Old: You should be able to extend a class behavior, without modifying it.

#### LSP: The Liskov Substitution Principle
Any interface's realization should be interchangeable in any place.

#### ISP: The Interface Segregation Principle
Don't force clients to implement interface they don't use.

#### DIP: The Dependency Inversion Principle
Depend on abstractions, not on concretions.
