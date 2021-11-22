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