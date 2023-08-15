# Python programming

## Python is simple 

There are lists, maps, and functions.  With these three elements, you can build simple programs and understand what they are doing.

- Functions take input and create output.  For example 
```
def add(x,y):
  return x+y 
```
returns the result of adding two input numbers, x and y.  You could "call" this function by typing:
```
add(1,1) # the returned output is 2
```

Now in the real world we might have more complex inputs then two simple numbers.  So, you need to know about lists and maps, which are often the input or output to a function.  Lets take a guy, bob.

Bob has an ID, of 1234.  Like, it's his social security number.  He also has a name, Bob.  We want a computer to be able
to store him in a database.  To do this, we need to tell the computer *HOW* to store him.   You can store him in a list like this:
```
1234 Bob
2222 Suzan
...
```
But what if you wanted a program to instantly be able to find out the persons name , whose ID was 1234? Then you could make a "map".  A map makes it so you can look up an entry immediately, rather then reading the entries from top to bottom. 

- lists are ordered collections of items.  i.e. [1234, "bob"].
- maps are unordered collections of items that can be looked up by a key.  i.e. `{"id":1234, "first-name":"bob"} has 2 keys, "id" and "first-name".  Bob's id is 1234.

Lists are great when things need to be *ordered*.
Maps are great when things need to be *searched*.
You cant use both at once - they are different ways of storing data.  Just the same that organizing your bookshelf by the year a book was written, vs. the name of the author - would result in a totally different bookshelf, choosing an ordered vs keyed data type for storing information is not forgivable.  The wrong choice will result in lost information (i.e. you lost the ordering b/c you used a map) , or slower performance (i.e. you have to scan a file of 1000 names to get to ID 4433).

Ok now lets look at a simple program that stores pets... 

## A simple computer program

```
# This is a list to store our pets.  Lets assume they're ordered in the order which we bought them.
# we start out w/ 2 pets, fido, and lido... 


pets = [ {"name":"fido", "type":"dog"} , {"name":"lido", "type":"cat"} ]

# Our persons are stored as a map.  We can look up id 1234 instantly, to find bob's full record.
persons = { "1234":{"id":1234, "first-name":"bob"} }

# We have a third table to define "owners" of pets.  Bob owns fido... 
owners = {{1234:"fido"}}

# Now here are some typical functions you might have:

# This function adds a pet with a given name and type to our list
def add_pet(name, type):
    pets.append({'name': name, 'type': type})  # Add the pet to the list
    print(f"Added {name} the {type}")          # Print a confirmation message

# This function prints all the pets in our list
def list_pets():
    for pet in pets:                            # Loop through each pet in the list
        print(f"{pet['name']} is a {pet['type']}") # Print the pet's name and type

# This function finds a pet by name
def get_pet(name):
    for pet in pets:                            # Loop through each pet in the list
        if pet['name'] == name:                 # If the pet's name matches the given name
            return pet                          # Return the pet
    return None                                 # If no match is found, return None

# This function finds all pets of a certain type using recursion
def query_pets(type, index=0):
    if index < len(pets):                       # If the index is within bounds of the list
        pet = pets[index]                       # Get the pet at the current index
        if pet['type'] == type:                 # If the pet's type matches the given type
            yield pet                           # Yield (produce) the pet
        yield from query_pets(type, index + 1)  # Recursively call with the next index

# Example Usage
add_pet('Buddy', 'Dog')     # Add a dog named Buddy
add_pet('Whiskers', 'Cat')  # Add a cat named Whiskers
list_pets()                 # Print all pets

# Search for a pet by name and print the result
pet = get_pet('Buddy')
if pet:                     
    print(f"Found {pet['name']} the {pet['type']}") # If found, print the pet's details
else:
    print('Pet not found')                           # If not found, print an error message

# Query all dogs and print them
print('Querying all Dogs:')
for pet in query_pets('Dog'):                        # Loop through all dogs found by query_pets
    print(f"{pet['name']} is a {pet['type']}")       # Print each dog's details
```

This was a rough and simple intro to python but it should serve as a solid foundation to understand most problems we'll look at.