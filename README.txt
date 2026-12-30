OOP Relationships: Inheritance, Composition, Aggregation

1. INHERITANCE
Definition: A class inherits attributes and methods from another class.
Relationship: IS-A
Example: Dog is an Animal.
Code example: class Dog(Animal)
Advantage: Code reuse and method overriding.

2. COMPOSITION
Definition: A class creates and owns objects of another class.
Relationship: Strong HAS-A
Example: Car has an Engine.
Code example: self.engine = Engine()
Advantage: Encapsulation and modular design.

3. AGGREGATION
Definition: A class references independently existing objects.
Relationship: Weak HAS-A
Example: University has Teachers.
Code example: University("Example University", [teacher1, teacher2])
Advantage: Flexibility and independent object lifecycles.

COMPARISON TABLE

Feature       | Inheritance       | Composition        | Aggregation
--------------|-------------------|--------------------|-------------------
Relationship  | IS-A              | Strong HAS-A       | Weak HAS-A
Dependency    | Child on parent   | Whole owns parts   | Independent parts
Object life   | Not applicable    | Closely connected  | Independent
Example       | Dog / Animal      | Car / Engine       | University / Teacher
Code reuse    | Inheritance       | Delegation         | Object references
