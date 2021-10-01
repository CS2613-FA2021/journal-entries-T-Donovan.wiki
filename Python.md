Welcome to the Python journal-entries-T-Donovan wiki!

# Week 1

## Question 1

### 9/15/2021 
- Watched informational videos on how to use GitHub along with Visual Code to get a better understanding of how to use both applications in unison. [Video Link.](https://www.youtube.com/watch?v=3Tn58KQvWtU)

### 9/16/2021 
- Watched a video explaining Object Oriented Programming (OOP) in python that was very helpful. [OOP Video Link.](https://www.youtube.com/watch?v=JeznW_7DlB0)
- Learned from that video how to overload a parent class's variables, you need to define another __init__ in the child class. See the example below.

> A unique feature about python is that it uses the indentation of lines to define what code block belongs to a statement. An example of this can be seen in the code block below.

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


***


# Week 2

### 9/22/2021

- Compiled my program for the first time to see if it would compile without any errors, and luckily I had not made any errors so far
- Ran into an issue where the dog list I had created was not recognized outside of the `Kennel()` class. It was previously `dog_list.append(Dog(name, weight, days))`, but then after some research, and referring back to when I had to get variables in java, I came to the solution of having to refer to the class the dog_list was from. I then changed the line to `kennel.dog_list.append(Dog(name, weight, days))`, and that fixed the issue.

### 9/23/2021

I have now created the beginning of the textual interface for the menu of the dog program
```python
while(selection != 'X'):

    selection = input('Enter: A - Add, R - Remove, P - Print, X - Close')
    selection = selection.upper()

    if selection == 'A':
        name = input("Enter dogs name: ")
        weight = input("Enter dogs weight: ")
        days = input("Enter how many days the dog will be staying: ")
        kennel.dog_list.append(Dog(name, weight, days))

    elif selection == 'R':
        #Remove dog from array
        value = input("Enter the Dogs name: ")
        value2 = input("Enter the Dogs weight: ")
        kennel.dog_list.remove(value, value2)

    elif selection == 'P':
        #Print list
        print(*kennel.dog_list, sep=", ")

    elif selection == 'X':
        selection = 'X'
    
    else:
        print("Invalid input.")

#exit program
sys.exit("Exiting program.")
```

***

# Week 3

### 9/25/2021
- Learned that in order to import a class you must first tell python where the class is. See below

`import Dog` This is the wrong way

`from Dog import Dog` This is the right way and will import the class from the Dog python file

***

- Added the addDog method using the .append method for the list I am using to store the dogs.
- Learned how to make/construct a `for` statement in python while creating the print method to print my list of dogs.
```python
for i in range(len(self.dog_list)):
```
- After learning how to use the `for` loop, I added the removeDog method that uses the .pop method for python lists because I could then loop through the list to find the correct dog to remove.

> Something that I have not mentioned yet but I find interesting is that python does not require you to declare your variables or their type before you can use them. Personally, I find that it makes it easier to pick up as a language and slightly faster to program with.

***

**While adding the getCost method to my program I learned how to format the float variable to two decimal places to fit how a price would be displayed.**
```python
def getCost(self):
    cost = self.dog_list[len(self.dog_list) - 1].cost()
    cost_format = "{:.2f}".format(cost) #Using this .format method to only display two decimals
    print("You owe: $" + cost_format)
```

***

**Added proper logic for calculating and checking the current units of the kennel, and if there was room to add another small/big dog.**
```python
if(weight >= 10):
    if(kennel.current_units + kennel.BIG_DOG > 15):
        print("Sorry, there is not enough room in the kennel\n")
    else:
        kennel.addDog(name, weight, days, age)
        print(name + " was added successfully!\n")
        kennel.current_units = kennel.current_units + kennel.BIG_DOG
        kennel.getCost()
else:
    if(kennel.current_units + kennel.SMALL_DOG > 15):
        print("Sorry, there is not enough room in the kennel\n")
    else:
        kennel.addDog(name, weight, days, age)
        print(name + " was added successfully!\n")
        kennel.current_units = kennel.current_units + kennel.SMALL_DOG
        kennel.getCost()
```

***

### 9/28/2021

## Question 2

**Firstly added the menu functionality and tested calling the functions that I will be putting the methods in**
```python
selection = ''
while(selection != 'X'):

    selection = input('Make a selection:\n\t\tR: Replace a Word\n\t\tI: Replace a Word at a given index\n\t\tD: Print the Dictionary\n\t\tP: Print the Paragraph\n\t\tC: Print the Most Common Word\n\t\tX: Exit the program\n')
    selection = selection.upper()

    if selection == 'R':

        old_word = input("Input the word you would like to replace:\n")
        new_word = input("Input the word you want to use as the replacement:\n")
        PgFunctions.replace_word(dict, old_word, new_word)
        
    elif selection == 'I':

        index = int(input("Input an index:\n"))
        new_word = input("Input the word you want to use as the replacement:\n")
        PgFunctions.replace_word_index(dict, index, new_word)
        
    elif selection == 'D':
        PgFunctions.print_dict(dict)
        
    elif selection == 'P':
        PgFunctions.print_para(dict)
        
    elif selection == 'C':
        PgFunctions.common_word(dict)
        
    elif selection == 'X':
        selection = 'X'
    
    else:
        print("Invalid input.")

#exit program
sys.exit("Exiting program.")
```

- Added the paragraph input to the start of the program
- Added the functionality to put the paragraph into a dictionary
> Doing this I learned another unique feature about python. When comparing letters in python you can directly use the letter and not have to use their ASCII values. In other languages, I struggled with using ASCII characters to reference letters. This made it a lot easier to make the below `if` condition.

```python
if(((para[i] <= 'Z') and (para[i] >= 'A')) or ((para[i] <= 'z') and (para[i] >= 'a'))): #If character is a letter
```
- The replace word function turned out to be a lot easier to make than I previously thought.
The logic for this was done with a small `for` loop
```python
counter = 0

    for i in range (len(dict)):
        if(dict[i] == word):
            dict[i] = new_word
            counter += 1
```

I ran into some problems with the function that replaces a word at a given index in the dictionary because when initially taking the input for the index I did not cast it as an integer, so when adding the word you inputted, it would make a new index but the key of it was a string. I found this error when using pytest on the function and the `assert` statement was failing when I ran pytest. This was obviously a problem and was fixed by casting the input as an integer as see below.

```python
index = int(input("Input an index:\n"))
```

- Added the print dictionary in legible form function with no problems run into.
- Reusing some of the code for scanning and sorting the dictionary from the *print dictionary* function I was able to create the function to find the most common word.

> The code I used in both the *print dictionary*, and *most common word* can be seen below

```python
sort_list = []

for i in dictionary.values():
    sort_list.append(i)

sort_list.sort()

nodupe_list = []

nodupe_list.append(sort_list[0])

for i in range (len(sort_list) - 1):
    if(sort_list[i] != sort_list[i + 1]):
        nodupe_list.append(sort_list[i + 1])
```

- Added the method to print the paragraph currently in the dictionary

## Question 3
- Created a province dictionary with the abbreviations of the provinces as the index
- Created a dictionary with the zones and their respective costs

**I decided that making a `class Garden` would be an efficient way of being able to handle all of the gardens and their corresponding attributes. I also added the following methods to this class:**

- area() - Calculates the area of the garden with the given parameters from the current garden object being called
- set_cost() - Calculates the cost using the given formulas along with the given percentages and numbers based on the garden that is being called
- get_prov() - Gets the province abbreviation from the garden ID
- to_string() - Puts all of the garden variables into a readable comma listed string

> Found out that when casting a variable to a `bool` in python it will default the value to True. This happened when I cast the sprinkler status to bool when initializing a type garden object.

**I added functionality to make the program read the CSV file given. See below**

I used the `encoding='utf-8-sig'` to get rid of the characters being read at the beginning of the list

```python
garden = []

with open('Gardens.csv', encoding='utf-8-sig') as csv_file:
    csv_reader = csv.reader(csv_file, delimiter=',')

    for row in csv_reader:
        temp = Garden(row[0],
                    row[1],
                    row[2],
                    row[3],
                    row[4],
                    row[5],
                    row[6],
                    row[7],
                    row[8],
                    row[9])
        garden.append(temp)

csv_file.close()
```

- Added the menu with the same design used in previous questions. Along with implementing the add function into it, so users can add gardens to the list of gardens.

From here I was able to implement the rest of the functions with the only obstacles being the occasional logic error I would run into but a quick fix.

# Things to note about python as a language:

**This list consists of things that I learned about python as a language while using it for this assignment.**

- Python is a fast language in terms of developing a program. It is easy to set up a base program and work from there.

- This makes the language a good entry point for beginner programmers since you don't have to worry about things like declaring variables or knowing what return types to put on functions. In other languages like Java, this would be necessary to do

- Another advantage of using python is the countless libraries it has. There is pretty much a library for everything meaning you can accomplish most tasks by referencing premade functions and methods.

- The readability of the language is also different than most languages. For things like how java uses brackets to determine where code goes under a function, and this can lead to people adopting their own style to formation their code. Python does it with tabs therefore with different people it is still roughly in the same format.
