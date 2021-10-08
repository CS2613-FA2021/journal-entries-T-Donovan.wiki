# Week 1

## Question 1

### 10/6/2021

**Learned two ways of initializing variables:**
- `let` This is used to initialize or define a variable and the value of that variable can be changed later in the program.
- `const` This is used when initializing a variable that will not change and cannot change.

**What type of language is JavaScript?**

JavaScript is a dynamic language. This means compared to other static languages where when you declare a variable you would have to also declare its type, while Javascript does not need the type of a variable when given a value because it will change the type of that variable to the value that is being assigned to it. **This behaviour is similar to Python**

Objects Can be Defined as shown below:
```JavaScript
let person = {
    name: 'bob',
    age: 21
}
```

**Implemented a few classes and functions into Kennel.js:**

Compared to Python Question 1 I have written the following more efficiently and reduced the amount of if/else if/else statements.

- AddDog function:

```JavaScript
addDog(name, weight, days, age) {

    let dog = new BigDog(name, weight, days, age)

    if (weight < 10) dog = new SmallDog(name, weight, days)

    this.dogList.push(dog)
}
```

- removeDog function:

```JavaScript
removeDog(name) {

    let index = this.dogList.findIndex(dog => dog.name == name)

    if (index < 0) {
        this.dogList.splice(index, 1)
        console.log(name + ' was removed successfully!')
        return
    }
    
    console.log('List did not contain ' + name)
}
```

**Made the classes and constructors for the dogs and their types (small dogs and big dogs):**

> Note that the following classes do have methods inside of them, but here I am only displaying the classes with the constructors themselves

```JavaScript
class Dog {
    constructor(name, weight, days) {
        this.name = name
        this.weight = weight
        this.days = days
    }
}

class SmallDog extends Dog {

}

class BigDog extends Dog {
    constructor(name, weight, days, age) {
        super(name, weight, days)
        this.age = age
    }
}
```

**Instead of a while loop with a bunch of if statements like my previous assignment I am now using a switch statement:**

```JavaScript
let selection = userSelection[0]

for (let i = 0; i < userSelection.length; i++) {

    console.log('Make A Selection: Add a Dog (A), Remove a Dog (R), Print Kennel List (P), Exit Program (X)\n' + userSelection[i])

    while (selection != 'X') {

        switch (selection) {
            case A:

                break;
            case R:

                break;
            case P:

                break;
            default:
                console.log('Invalid Input.\n')
        }
    }
}
```

### Current Plans:

- Implement a print method in the Kennel class

- Start making the menu functionality with the actual methods in the classes I have made

- Possibly put the dog classes in their corresponding .js files

