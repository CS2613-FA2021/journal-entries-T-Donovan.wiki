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

### 10/14/2021

- Added `getCost` and `printDog` methods to `Kennel` class.

```JavaScript
getCost() {
    let cost = this.dogList[this.dogList.length - 1].cost()
    cost = cost.toFixed(2);
    console.log("You owe: $" + cost + '\n')
}

printDog() {
    for(let i = 0; i < this.dogList.length; i++){
        console.log(this.dogList[i].toString())
    }
}
```

- Found out the error I kept running into was caused by my switch statement not referring to the correct variable.

Changed from `selection` to `userSelection[i]`. This error was from previous early version testing.

- Added functionality into the menu cases so it can take input and run methods accordingly

```JavaScript
for (let i = 0; i < userSelection.length; i++) {
    
    console.log('Make A Selection: Add a Dog (A), Remove a Dog (R), Print Kennel List (P), Exit Program (X)\n' + userSelection[i])
    
    if (userSelection[i] == 'X') {
        console.log("Exiting program\n")
        return
    }
    switch (userSelection[i]) {
        case 'A':

            if(!dogInput[i]) {
                console.log('No more dog inputs\n')
                break
            }
            let temp = dogInput[i].split(",")

            let name = temp[0]
            let weight = temp[1]
            let days = temp[2]
            
            let senior = false

            if (weight >= 10) {

                let age_num = ageInput[ageCount]
                ageCount++

                if (age_num > 9) {
                    senior = true
                }
            }

            if (weight >= 10) {
                if (kennel.currentUnits + kennel.bigDog > 15) {
                    console.log("Sorry, there is not enough room in the kennel")
                }
                else {
                    kennel.addDog(name, weight, days, senior)
                    console.log(name + " was added successfully!")
                    kennel.currentUnits += kennel.bigDog
                    kennel.getCost()
                }
            }
            else {
                if (kennel.currentUnits + kennel.smallDog > 15) {
                    console.log("Sorry, there is not enough room in the kennel")
                }
                else {
                    kennel.addDog(name, weight, days, senior)
                    console.log(name + " was added successfully!")
                    kennel.currentUnits += kennel.smallDog
                    kennel.getCost()
                }
            }

            break;
        case 'R':
            //console.log('name: ' + name)
            let x = dogInput[i]
            kennel.removeDog(x)
            break;
        case 'P':
            kennel.printDog()
            break;
        default:
            console.log('Invalid Input.\n')
    }

}
```

ToDo:

- Put various consol.log statements through the program to make sure it is operating correctly

# Week 2

## Question 2

### 10/21/2021

- Created the Synchronous function easily by using a nested `for` loop

- Learned how to implement a timer with the `consol.time` and `console.timeEnd` commands

```JavaScript
let Synctotal = 0

console.time('Sync Time')
for (let i = 0; i < matrix.length; i++) {
    for (let j = 0; j < matrix[i].length; j++) {
        Synctotal += matrix[i][j]
    }
}

console.log("Sync Total: " + Synctotal)
console.timeEnd('Sync Time')
```

- For the Asynchronous function, I decided I wanted the program to continue to add the elements on each row together to get a total for each row then to add those total values to each other to get the value of the matrix.

```JavaScript
function sumRow(row) {
    return new Promise((resolve, reject) => {

        let sum = 0

        for (let j = 0; j < row.length; j++) {
            sum += row[j]
        }

        resolve(sum)
    })

}

async function sumMatrix(mtrx) {

    let Asynctotal = 0

    for (let i = 0; i < mtrx.length; i++) {
        Asynctotal += await Promise.resolve(sumRow(mtrx[i]))
    }
    console.log("ASync Total: " + Asynctotal)
    console.timeEnd('ASync Time')
}

console.time('ASync Time')
sumMatrix(matrix);
```

## Question 3

- Learned and made an account to get access to the API for the IMDb movies

To Do:

- Learn how to make a search for just a specific movie and not all movies containing searched keywords.

- Make calculate similarity function