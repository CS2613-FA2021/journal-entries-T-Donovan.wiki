Welcome to the Python journal-entries-T-Donovan wiki!

# Week 1

9/15/2021 
- Watched informational videos on how to use GitHub along with Visual Code to get a better understanding of how to use both applications in unison. [Video Link.](https://www.youtube.com/watch?v=3Tn58KQvWtU)

9/16/2021 
- Watched a video explaining Object Oriented Programming (OOP) in python that was very helpful. [OOP Video Link.](https://www.youtube.com/watch?v=JeznW_7DlB0)
- Learned from that video how to overload a parent classes variables, you need to define another __init__ in the child class. See the example below.
```python
#This is the parent class
class Dog:
    def __init__(self, name, weight, days)
        self.name = name
        self.weight = weight
        self.days = days

#This is a child class of Dog with overloaded instance variables
class BigDog(Dog):
    def __init__(self, name, weight, days, age)
        super().__init__(name, weight, days) #This super() function is similar to java's super() function
        self.age = age
```