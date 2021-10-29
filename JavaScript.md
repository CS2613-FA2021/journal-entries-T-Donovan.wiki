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

# Week 3

## Question 3

- Made an account to get access to the API for the IMDb movies

- Made classes for both Title and Cast

```JavaScript
export default class Title {

    constructor(id, title) {
        this.id = id
        this.title = title
        this.castMbrs = []
    }

    calcCastSim(title) {

    }

}
```

```JavaScript
export default class Cast {
    constructor(id) {
        this.id = id
        this.name = null
        this.birthdayMatch = false
    }

    setBirthMatch(){
        this.birthdayMatch = true
    }
}
```

- For this question, I decided I wanted to use node-fetch which requires a package.json as seen below

```JavaScript
{
  "name": "q3",
  "version": "1.0.0",
  "description": "",
  "main": "Cast.js",
  "type": "module",
  "dependencies": {
    "node-fetch": "^3.0.0",
    "xmlhttprequest": "^1.8.0"
  },
  "devDependencies": {},
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}

```

- With this set up I was able to make the first function for IMDbFunction.js which was getTitle.

- I also have these constants and a replaceSpace function set up at the top of the IMDbFunction file

```JavaScript
import fetch from 'node-fetch'

const key = "insert key here"

const options = {
    "method": "GET",
    "hostname": "imdb8.p.rapidapi.com",
    "port": null,
    "path": null,
    "headers": {
        "x-rapidapi-host": "imdb8.p.rapidapi.com",
        "x-rapidapi-key": key,
        "useQueryString": true,
        "Accept": "application/json"
    }
}

function replaceSpaces(movieName) {
    var copyMovie = movieName.replace("", "");
    var newName = movieName.replace(" ", "%20");
    while (newName !== copyMovie) {
        copyMovie = newName;
        newName = newName.replace(" ", "%20");
    }
    return newName;
};
```

**getTitle() Function:**

```JavaScript
async function getTitle(input){

    options.path = "/title/find?q=" + replaceSpaces(input)
    
    const response = await fetch('https://' + options.hostname + options.path, options)
    return response.json()

}
```

- With the getTile function in place it was pretty easy to follow up and make a getCast, getName, and getBday function as well because it only really required an options.path change.

```Java Script
async function getCast(titleid){

    options.path = "/title/get-top-cast?tconst=" + titleid

    const response = await fetch('https://' + options.hostname + options.path, options)
    return response.json()

}

async function getBday(date){

    let month = +(date.split(" ")[0]) // splice date input to get month
    let day = +(date.split(" ")[1]) // splice date input to get day

    options.path = "/actors/list-born-today?month=" + month + "&day=" + day
        
    const response = await fetch('https://' + options.hostname + options.path, options)
    return response.json()

}

async function getName(id){

    options.path = "/actors/get-bio?nconst=" + id
        
    const response = await fetch('https://' + options.hostname + options.path, options)
    return response.json()

}
```

- These were all exported with one line at the bottom of the code `export default {getTitle, getCast, getBday, getName}`

- To start the IMDbdriver file I made the necessary imports and defined read line

```JavaScript
import IMDbFunctions from './IMDbFunction.js'
import Title from './Title.js'
import Cast from './Cast.js'
import readLine from 'readline'

var titles = []
var matchList = []

var rl = readLine.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

- From here I was able to make my first question function, this function is well commented to understand what is going on, because as I have realized, it is easy to get lost in the steps of it

```JavaScript
//Finds the movie/series by title
const question = (i) => {
    return new Promise((resolve, reject) => {
        rl.question(`Enter movie ${i + 1}: `, (answer) => { //get movie name from user
            IMDbFunctions.getTitle(answer).then(data => {
                if (!data.results) { //do this if no results are found from their given movie name
                    console.log('no results found');
                    return //stop function
                }

                let id = data.results[0].id.split('/') //split off movie id
                let titleName = data.results[0].title //title name is the first in split data results
                let title = new Title(id[2], titleName) //store retrieved data in Title object
                resolve(title) //resolve the title object made above
            })
        })
    })
}
```

- Added the main loop as an Asynchronous function

```JavaScript
(async function () {
    for (let i = 0; i < 3; i++) {
        await question(i).then((title) => {
            titles.push(title) // store title object in titles array
        })

        await IMDbFunctions.getCast(titles[i].id).then(data => {
            for (const element of data) {
                let cast = new Cast(element)
                titles[i].castMbrs.push(cast)
            }
        })

    }

    //same birthday checker
    await question2().then(async (bdayActors) => {

        //appending cast members of all movies to one list
        for (const t of titles) {
            for (const c of t.castMbrs) {
                matchList.push(c)
            }
        }

        let count = 0

        for (const a of bdayActors) {
            for (const m of matchList) {
                if (m.id == a) {
                    if (count == 0) {
                        console.log("\nFrom these casts, you share birthdays with: ")
                    }
                    m.setBirthMatch()
                    let splitId = m.id.split("/")
                    await IMDbFunctions.getName(splitId[2]).then((data) => {
                        console.log(data.realName + "\n")
                    })
                    count++
                    break
                }
            }

            if (count >= 3) {
                break
            }
        }

        if (count <= 0) {
            console.log("You do not share a birthday with anyone in these casts")
        }
    })

    rl.close()

})()//start of program
```

- Added the similarity calculator functionality to `class Title`

```JavaScript
export default class Title {

    constructor(id, title) {
        this.id = id
        this.title = title
        this.castMbrs = []
    }

    calcCastSim(title) {

        console.log('\nComparing 1: ' + this.title + ', to 2: ' + title.title)
        let count = 0
        for(const el of this.castMbrs){
            for(const e of title.castMbrs){
                if(el.id === e.id) count++
            }
        }
        let score = Math.round(100 * count / this.castMbrs.length)
        console.log("Similarity Score: " + score)
        return score
    }

}
```

- Using the finished `calcCastSim()` function I am able to now compare the inputted titles

> This was implemented below the `rl.close()` line in the previous main loop of the program

```JavaScript
    //Cast similarity score calculations
    let total = titles[0].calcCastSim(titles[1])
    total += titles[0].calcCastSim(titles[2])
    total += titles[1].calcCastSim(titles[2])

    console.log("\nComparing 1: " + titles[0].title + ", to 2: " + titles[1].title + ", to 3: " + titles[2].title)
    console.log("Similarity Score: " + total/3 + "\n")
```

**This concludes the JavaScript Assignment**

