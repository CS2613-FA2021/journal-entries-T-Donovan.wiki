# Question 1

## The rabbit hole of things I'd need to learn

### Learn how to make a list
- From the question description, I determined that I would need a list of the colours specified so I made one.

```Racket
(define a (list "red" "Orange" "Yellow" "Green" "Blue" "Purple"))
```

### How does recursion work in Racket?
- In previous classes, I was told that Racket uses recursion to loop, and knowing that I would need to loop around this list of colours I would have to find a method of doing so.

- I learned that most people when needing to go through a list using the `(rest lst)` function where it returns the list passed to it without the very first item. 

### How do I check for conditions?

From this, I determined that I would need a way to end the recursion, so I decided I would check if the list was empty. However, I don't know how to check for conditions.

- In racket checking conditions goes like this:

> This Code specifically checks if a list is empty, and if the list is empty then it returns void

```Racket
(define (is-empty lst)
    (cond
       [(empty? lst) (void)]
       )
```

Combining these together I got:

```Racket
#lang slideshow
(require 2htdp/image)

;(circle 20 "solid" "blue")

(define a (list "red" "Orange" "Yellow" "Green" "Blue" "Purple"))

(define (Rainbow lst)
  (cond
   [(empty? lst) (void)]
   [else (print (circle 20 "solid" (first lst)))
         (Rainbow (rest lst))]))

(Rainbow a)
```

# Question 2

The algorithm used is one where you take the first number in a list of numbers and compare it to all the other numbers in that list. From there It will remove the other numbers based on their divisibility, which makes the list of primes.

## Is Divisible? function

- This function takes two parameters and checks if one is divisible by the other

> The comments should explain well how it works

The purpose of this function is to return whether or not a number will be added to the list of prime numbers.

```Racket
; Takes 2 numbers as parameters. Returns True if x % y = 0 or False otherwise

(define (is-div x y)
  (cond
    [(zero? (remainder x y)) #t] ; If remainder is zero return a true
    [(positive? (remainder x y)) #f] ; if remainder is not zero (positive) return false
   )
) 
```

## Drop Divisible Function

This function is pretty self-explanatory. It drops the number from the list if it is divisible.

> The functions comments should explain what each line is doing

```Racket
(define (drop-divisible number lst)
  (cond
    [(empty? lst) true] ; if the list is empty return true
    [(is-div number (first lst)) false] ; checking if the first element in the list is divisable
    [ else (drop-divisible number (rest lst))] ; recurse with the rest of the list till it is empty
   )
)
```

## prime function

This is the function that is called to make the list of prime numbers. By using the other functions it is able to do this.

> The comments should give an explanation as to what is happening

```Racket
(define (primes n)
  (if (= n 2) (list 2) ;if inputted number is 2 the list of primes is 2
  (local
    [(define create-list (primes (sub1 n)))] ;subtract one
        (if (drop-divisible n create-list) ;check if the number is divisable
            (append create-list (list n)) ;if its not evenly divisable, add it to the prime list
                  create-list))))
```

# Question 3

- Most of the code in the solution to this question was taken from the Q3 helper file.

## My changes to the functions

- In this function, I changed the parameters to be the values the operation was going to be on. Meaning there are now two parameters.

```Racket
(define (entry-frames x y)
  (add1 (- (string->number y) (string->number x)))
  )
```

- Because of these changes I had made in the previous function, the recursive function ended up like this.

This function starts from the front of the list and then moves through the rest of the list recursively. The acc value is the total of whast it has added up so far. Then when the list is empty it returns the acc value.

```Racket
(define (count-frames xexpr)
  (define (count-frames-helper lst acc)
    (cond
      [(empty? lst) acc]
      [else
       (define a (list-ref lst 0))
       (define b (se-path* '(entry #:in) a))
       (define c (se-path* '(entry #:out) a))
       (count-frames-helper (rest lst) (+ acc (entry-frames b c)))]
     )
   )
  
  (count-frames-helper (se-path*/list '(playlist) xexpr) 0)
)
```

## The following code is from the RQ3 help file

```Racket
; Loads the data and converts it to an X-expr
(define (load-xexpr path)
 (define cleaner (eliminate-whitespace '(property) not))
 (xml->xexpr (cleaner (document-element (read-xml/document (open-input-file path))))))

;;Binds test1 to the X-expr.
(define test1 (load-xexpr "test1.xml"))
(define test2 (load-xexpr "test2.xml"))

; Function calls below

(define entries1 (se-path*/list '(playlist) test1))
(define entries2 (se-path*/list '(playlist) test2))
```

# Syntax

- All mathematical operations follow a version of polish notation with the operator preceding the operands

`(+ 5 4)    (/ 2 2)   (+ (* 8 7 ) 3)`

Essentially the whole language is built around polish notation.

- Variables are defined using the same syntax as defining functions has expected types such as int, string, list but can also have images such as circles and squares assigned to variables 

- Variables are set using the syntax (define n 2) 
- Variables can be reassigned using the set! command List can be appended to using the cons command this means that to reasign a list with an append value you can use the syntax 
`(set! a (cons newval a))`


## Functions

- created using the syntax

`(define (primes n)`

- Called using the syntax

`(primes 12)`

- It uses the first opening brace to show the beginning of the function all the way to the matching brace to show the end

- Does not have a return method but instead returns the last value in the function, for example:

`((define (test x) (x*2))`

# Supported Paradigms

- Reflective Programming

- Imperative Programming

- Logical Programming

- Functional Programming

- Object-Oriented Programming

- Meta Programming

- Modular Paradigm

Rackets problems are mostly handled in functional programming.
Pure functions are: 

- Easier to test
- Functional programming leads to fewer bugs
- Recursion is simpler, but it is difficult to implement both new operations and new types.

Racket can:
- Pass a class to a function
- Return a class from a method
- Store one in a data structure, and also retrieve it from that structure.

Metaprogramming enables the debugging program to be separate from the source program. This protects the source program as well as, allows the user to interact with the debugging interface.

# Data Structures & Libraries

- Racket has a good amount of data structures that have their benefits for different types of tasks.

- Hash tables, vectors and structure types are mutable and immutable. If it is not required for the structure to be mutable, it is recommended for the structure to be initialized as an immutable structure as Racket optimizes immutable structures better for speed.

- A growable vector is a vector whose length can change over time 

- Racket has Maps, Dictionaries and Hashes data structures built-in, 

# Under The Hood

- Racket uses Scheme which uses Lisp.

- Lisp is based on mathematics and based on functional programming.

- Racket syntax can be modified to make it into its own version of a programming language.

- You can define new functions to extend the language.

- It is also extendable with plugins.

- You can edit source files with DrRacket. 

- DrRacket is Racket’s GUI code editor.

- You can also use a generic text editor, But DrRacket lets you immediately run your code and see if it is functional.