# Guido Van Rossum created python

# python3
- easy to pickup
- well documented
- widely used

# python3 applications
- Flask
- Tensorflow
- automation

# style
- class names
- CapWords convention
- class MyDog
- functions
- lower case
```
def calculate_force(mass, acc):
    force = mass * acc
```
- variables
- lower case
- force = mass * acc
- indentation
- 4 spaces
- comments
- augments code
- block comments
- multiple lines
- inline comments
- short comment at end of code line
- why clean code
- manageable
- readable

# command line and ide
- refresher, https://www.codecademy.com/learn/learn-the-command-line/modules/learn-the-command-line-navigation/cheatsheet
- python file.py
- Visual Studio Code
- PyCharm
- Jupyter Notebook

# program structure
- main
```
def main():
    function()
```
- function()
- if __name__ == "__main__':
- function
```
def function():
    pass # placeholder and does nothing
```

# comments
- use # to start comment
- block and inline comments

# input and output
- input('what is your name?')
- name = input('what is your name?')
- output
- print('Very nice to meet you', name, '!')
- formatted string literal
- print(f'very nice to meet you, {name}!')
- print(f'very nice to meet you, {name.upper}!')
- str.format()
- print('very nice to meet you, {}!".format(name))

# variables
- declaring
- casting
- printing the data type
- name = 'Name'
- temperature = str(97.5)
- type(temperature) - prints temperature data type

# data type
- integer
- temperature = int(101.2) - stores integer data type
- float
- temperature = float(101.2) - stores floating point data type
- boolean
- raining = bool('True') - stores boolean data type
- string
- temperature = str(97.2) - stores string data type

# operators
- arithmetic
- assignment
- comparison
- logical
- x+y
- x = y
- x == y
- x > 2 and y > 

# conditional
- if, elif, else
- if score >= 80":
- else:
- elif score > 65:

# loops
- for loop
- for num in nums:
- for loops with range()
- for i in range(3):
- nested for loops
- while loops
- while 1 < 6:
- infinite loops
- condition is always true and never terminates

# pass, break, continue
- pass is placeholder for condition that is met
- nothing gets executed
- break terminates loop for condition that is met
- continue skips over iteration for condition that is met

# error handling
- try, except, and finally
- try executes and except execute if try fails
- finally execute regardless of try and except

# function basics
- creating
- using
- parameters
- arguments
- def function(arg1): - create
- output = function(1) - using
- if arg1 == 1: - parameters
- 1 is the arg1 argument value - arguments

# recursion
- a function that calls itself
- contains recursive step and base case
- base case is the point where recursion stops
- advantages
- reduce repeated code
- advance data structure problems
- reduces complex task into smaller tasks

# lambda function
- simple anonymous function without name
- use lambda keyword
- lambda argument(s): expression
- can have multiple arguments but only one expression
- add_two = lambda x: x+2
- why
- quick function
- combine builtin functions to filter data
```
test = lambda x, y: math.sqrt(x*x+y*y)
print("test: " + str(test(1,1))
```

# classes and objects
- class Dog:
- pepper = Dog()
- constructor
- ```__init__()```
- destructor
- ```__del__()```
- use ```self``` keyword that points to the object

# access modifications
- public access modifier
- protected
- private
- by default all class member are public
- prefix _ before member makes it protected
- prefix __ before member makes it private

# encapsulation
- use the self to create variables to store data

# inheritance
- parent class - base class
- child class - derived class
- class Parent:
- class Child(Parent):

# polymorphism
- overriding class functions with same name

# string method
- indexing and slicing
- intro = "My name is Jeff"
- print(intro[0]) prints M
- print(intro[0:2] prints My
- negative indexing
- print(intro[-5,-1] prints Jeff
- len(intro) counts characters in string
- intro.lower() convert characters to lower case
- intro.split() converts string into list of strings
- by default uses whitespace as delimiter
- intro.split('name') uses name as delimiter

# lists
- ordered collection of different data types
- create list using []
- data = ['jim', 'beth', 'sam', 10, 5.5]
- print(data[0]) prints jim
- print(data[2,3]) printd sam, 10
- len(data) counts items in the list
- data.append(99) adds 99 to end of the list
- data.pop() removes first item from list
- data.pop(1) removes second item from list

# tuples
- hold sequence of items
- more memory efficient than list
- higher time efficiency than list
- immutable - can't modify item in tuple
- create tuple using ()
- data = ('abc', 123, 'def', 1.1)
- one item, data = ('abc',)
- use [] to index tuple, data[0] gets first item in tuple
- len(data) gets the number of items in tuple
- max(data) returns maximum value in tuple
- data.index('abc') returns the index of the tuple

# dictionaries
- key-value pairs like a map
- uses {} and : to create a dictionary
- data = {'cars':["toyota', 'ford'], 'dogs':['beagle','lab']}
- len(data) return the number of items in the dictionary
- data.update(data1), data1={'insects':['bee','wasp']}
- data.key() returns the keys of the dictionary
- data.value() returns the values of the dictionary

# sets
- immutable, unordered collection of unique elements
- can't hold mutable elements of lists, sets, dictionaries
- set is created using {} where items are separated by ,
- data = {123, '1bc', 5.5}

# queues and stacks
- not built into python
