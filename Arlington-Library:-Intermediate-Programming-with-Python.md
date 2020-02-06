The URL for the course syllabus is: https://github.com/bbig3831/introclass/wiki/Arlington-Library:-Intermediate-Programming-with-Python

The purpose of this course is to build upon the concepts taught in the intro course and cover more advanced but still fundamental concepts in Python as well as programming in general. By the end of the class students will hopefully have enough knowledge to write basic programs as well as understand documentation enough to learn more on their own. The class will cover the following topics:

* Pulling data from websites
* Operating system functions
* File input and output
* (More) lists, dictionaries, and sets
* Functions vs. methods
* Exception handling
* Data analysis with `pandas`
* While loops

These sections will contain basic snippets of code and some minor examples to show students how the code might look. At the end of the lesson, we'll go over some more in-depth examples to understand how these concepts can be combined to do some powerful things.

To follow along with the example code, you can use the following site:

[Replit Python](https://repl.it/languages/python3)

## 1. Pulling data from a website

Querying a website can be very complex but luckily Python has a module that makes it simple to do a basic query of a website. The module we'll be using is called the `requests` module, and the primary function we'll use is the `get` function:

```python
# Import the requests module
import requests

# Ping the website
response = requests.get("https://www.google.com")

# Display the response
print(response)
```

This response is a standard Hypertext Transfer Protocol (HTTP) response, with `200` meaning the request was successful. If for some reason the request number was different we could find what different responses mean online but the response code isn't really what we want, we want the content of the site. We can get this using the `text` property of the response:

```python
# Print the contents of the website
print(response.text)
```
This displays the HTML representation of the website. This by itself isn't too useful to look at but it's a good example of how simple it can be to pull information from a website. In a later example we'll see how this can be used more effectively.

More information on the `requests` module can be found here.
http://docs.python-requests.org/en/master/user/quickstart/

## 1.1 Exercise

Write a short python script to download some data from the following URL

```python
url = 'https://raw.githubusercontent.com/bbig3831/introclass/master/data/wine_reviews.txt'
```

### Solution

```python
import requests

url = 'https://raw.githubusercontent.com/bbig3831/introclass/master/data/wine_reviews.txt'

# Make the HTTP request
response = requests.get(url)
# Store the text in a variable
data = response.text
```

## 2. File input/output

Now that we've pulled data from the internet, we probably want to store it somewhere so that we can use it later. Reading and writing files are fundamental in programming.

The `open` function is the primary function used for  reading from and writing to files. `open` takes two arguments, the name of the file and the mode for which we're using the file, typically either read (`r`) or write (`w`), and returns a `file` object.

```python
# Open the file
f = open('test_file.txt', 'w')

# Display the file object
print(f)

# Write text into our file
f.write('This is our test text')

# Close the file
f.close()
```

This will write the text `This is our test text` to the file `test_file.txt` and save it. Once the file is written, we can access it again using the `open()` function. 

The snippet of code below shows a better way to read from a file. By using Python's **context manager**, we don't have to close the file when we're done with it.

```python
# Open the file
with open('test_file.txt', 'r') as f:
    # Read the file contents
    file_contents = f.read()

# Display the contents of the file
print(file_contents)
```

Running this, we see the text `This is our test text` displayed. This text was read from the file we created.

Information on how to read/write from files can be found on the Python website [here](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)

## 2.1 Operating system functions
Above we were able to create a file and write data to it, but how do we know where that data is saved? Python provides the ability to interact with our operating system, from simple things like listing the current working directory and the files in it to creating directories, moving files around, and running system commands. The code below prints the current working directory and the list of files in th
at directory

```python
# The os package is included with Python by default but isn't automatically imported, so we have to import it now
import os

# Print the current working directory
print(os.getcwd())

# Print the contents of the directory we're working in.
print(os.listdir())
```

In the list of items in the directory, we can see the test file we just created.

The `os` module has a lot of other useful functions.

```python
# Check whether a given path exists - the '.' refers to the current folder
os.path.exists('./data')

# Combine parts of a path easily
print(os.path.join('.','data','test_file.txt'))

# Make a new directory
os.mkdir('./data')
```

More information on user defined functions can be found on the Python website [here](https://docs.python.org/3/library/os.html)

## 2.2 Exercise

Using the `os` module, create a `data` directory if it doesn't yet exist. With the `os.path.join()` function, and the context manager, modify your Python script to store the data we downloaded in a file named `wine_reviews.txt` in the `data` directory. Try it yourself before checking the solution!

### Solution
```python
import os
import requests

# Set path variables
base_dir = os.getcwd()
data_dir = os.path.join(base_dir, 'data')

# URL for data
url = 'https://raw.githubusercontent.com/bbig3831/introclass/master/data/wine_reviews.txt'

# Make data directory if it doesn't exist
if not os.path.exists(data_dir):
  print('Making new data directory')
  os.mkdir(data_dir)

# Make the HTTP request
response = requests.get(url)
# Store the text in a variable
data = response.text

# Store wine data to file
data_file = os.path.join(data_dir, 'wine_reviews.txt')
with open(data_file, 'w') as my_file:
    wine_data = my_file.write()
```

## 3. Lists, dictionaries, and sets

We covered the basics of lists and dictionaries in the introductory course, but let's take a closer look at them now. We'll also learn about the new **set** data structure.

Lists can be populated with data when they are created, but it's also possible to add data to lists after they've been created. The list below shows a few **methods** that are useful for altering lists.

```python
test_list = ['a','b','c']
test_list.append('d') # Add an item to the end of the list
test_list.remove('a') # Remove an item from the list
test_list.insert(0, 'a') # Insert an item into a list, where the first input is the index to insert the item
```

More information on lists can be found on the Python website [here](https://docs.python.org/3/tutorial/datastructures.html)

### 3.1 Methods vs. functions

Notice that we referred to `append()`, `remove()`, and `insert()` as **methods**, not functions. What's the difference? 

In general, functions take some input and return an output. Inputs to functions, also called arguments, are data passed into the function that the function uses. Outputs are any data returned to the user once the function is complete.

Methods, however, act on **objects**, usually by either "getting" something from the object or "setting" something for the object. In the example above, we changed the `test_list` object by adding the letter `d`.

### 3.3 Additional functions and methods
In addition to the functionality covered above, there are a couple more useful things to know with regards to lists. One of them is the `index()` method. Given a list and a value, the `index()` method will give you the first index of that item in the list:

```python
# Define a list pre-populated with values
test_list = ['a', 'b', 'c']

# Get the index of 'b' in the list
print(test_list.index('b'))
```

Another function that we'll use later is the `split()` function. When called on a string, it splits the string into a list using the given separator. For example, if we have a comma separated string, we can use the code below to split it into a list object:

```python
# Define our comma separated string
comma_string = 'a,b,c'

# Split the string into a list
string_list = comma_string.split(',')

# Display the resulting list
print(string_list)
```

The `enumerate()` function allows us to access an item in a list as well as its index inside a `for` loop.

```python
test_list = ['a','b','c']
for idx, val in enumerate(test_list):
    print("Index {}: {}".format(idx, val))
```

## 3.1 Combining lists and files


Another useful function to know is the `readlines()` function. This returns a list where each item in the list is a single line in the file. We can use it in combination with a `for` list to examine the beginning of a file.

```python
# Open the file
with open('test_file.txt', 'r') as f:
    # Read the contents of the file into a list
    file_contents = f.readlines()

# Loop through the list of lines
for idx, line in enumerate(file_contents, start=1):
    # Print each line
    print(f"Line #{idx}: {line}")
```

Here we used a new feature in Python 3 called a **formatted string literal** to make our `print()` statement real clean. Read more about formatted string literals, or **f-strings**, here: https://docs.python.org/3/reference/lexical_analysis.html#formatted-string-literals

## 3.2 Sets

In Python, a `set` is a data type that is similar to a `list`, but it only stores **unique** items. Converting between the two is easy, and the following snippet will show the difference between the data structures.

```python
test_list = ['1','1','2','2','3','3']
test_set = set(test_list)
print(test_list)
print(test_set)
print(type(test_set))
print(list(test_set))
```

## 3.3 Comprehensions

Python has a very useful method of constructing lists and dictionaries called **comprehensions**. Take a look at the following snippet:

```python
import os

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

# Store wine data to variable
with open(data_file, 'r') as my_file:
    wine_data = my_file.readlines()

# Headers are the first item in the list
header_cols = wine_data[0].split('|')
# List comprehension!
header_cols = [col.title() for col in header_cols]
print(header_cols)
```

In the second to last line, we're constructing a new list using an in-line `for` loop inside a list. This is a **list comprehension**. You can also use them for dictionaries.

```python
# List comprehension!
header_cols = [col.lower() for col in header_cols]
print(header_cols)
header_dict = {col.title():col.lower() for col in header_cols}
print(header_dict)
```

## 3.4 Exercise

Let's try to use for loops, lists, and dictionaries to summarize the types of wine by country. Here are some suggested steps.

* Make an empty dictionary for `country_dict`
* Loop over the rows in `wine_reviews.txt`, skipping the header
* Store the country as the dictionary key and its wine varietals as the value
* Use `set()` to get the unique wines

### Solution

```python
import os

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

# Store wine data to variable
with open(data_file, 'r') as my_file:
    wine_data = my_file.readlines()

# Print headers
header_cols = wine_data[0].split('|')
for idx, col in enumerate(header_cols):
    print(f"Column {idx} - {col}")

# Print example lines - remember to skip the header!
for line in wine_data[1:5]:
    print(line)


# Group wine data by country
country_dict = {}
for line in wine_data[1:]:
    vals = line.split('|')[1]
    country = vals[1]
    if not country_dict.get(country):
        country_dict[country] = []
        country_dict[country].append(vals[-2])
    else:
        country_dict[country].append(vals[-2])

# Get unique wine varietals using dictionary comprehension
country_dict = {country:list(set(wines)) for country, wines in country_dict.items()}

# Print summary
print("Summary of wine varieties")
for country, wines in country_dict.items():
    print(f"\nCountry: {country}")
    print('\t- '+','.join(wines))
```


## 5. Exception Handling
In the exercises we've worked so far, whenever we've come across an error our program has stopped completely and an error has been displayed. This can be frustrating as sometimes, an error doesn't necessarily mean the rest of the program can't run. 

Luckily, Python has functionality that allows for errors to be "caught" and handled accordingly. Below is an example of something called a try-catch or `try...except` statement:

```python
# Try statement
try:
    # This will cause an error because 'test_variable' is not defined
    print(test_variable)
# Catch the exception
except Exception as err:
    # Display the error
    print('Exception Caught')
    print(err)

# Display finished
print('Finished Script')
```

Running the code above, we see `Exception Caught` printed as well as the output of the error message. Finally, we see the text `Finished Script` printed, meaning that the code didn't stop when the exception occurred. 

This is a simple example of a try-catch statement but understanding how they work is essential for many coding tasks, especially in cases where you may be unsure of the data you're working with. When querying a website or reading a new file, `try...except` statements allow you to handle problems in the data without completely halting your script.

It is good coding practice to be as specific with your exceptions as possible. In other words, think about whether you expect `KeyError`, a `SyntaxError`, etc.

More information on error handling can be found on the Python website [here](https://docs.python.org/3/tutorial/errors.html)

## 5.1 Exercise

In the exercise for this section, we're going to read in the data file as before, but this time using a try-except block. Since we're reading a file, we'll probably expect a

### Solution

```python
import os

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

# Try to open the data
try:
    with open(data_file, 'r') as my_file:
        wine_data = my_file.readlines()

except FileNotFoundError as e:
    print("File was not found!")
    print(e)
    # Exit the script
    quit()

# Print headers
header_cols = wine_data[0].split('|')
for idx, col in enumerate(header_cols):
    print(f"Column {idx} - {col}")
```

## 6. Data analysis with `pandas`

In the exercise above, we wrote a rather tedious loop to analyze the wine data. Thankfully, someone has already written a package for data analysis that is much easier to use. `pandas` is an incredibly popular Python package for data analysis. You can do all sorts of stuff with it. Let's take a look

```python
import os
import pandas as pd

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

# Load data
wine_data = pd.read_csv(data_file, sep='|', header=0)

# Print headers
print(wine_data.columns)
```

We've managed to get rid of a lot of code! Let's walk through what's going on:

* We're import `pandas` and **aliasing** it to `pd`
* We're loading the data via the `read_csv()` function
* We're printing columns with the `columns` attribute

Let's use `pandas`'s group-by functionality to get the unique wines by region.

```python
print(wine_data.groupby('country')['variety'].unique())
```

Once again, we've managed to cut out a big chunk of code by using this functionality.

## 6.1 Exercise

Let's write a function to group the wine data by any given column and return the unique values for a second column.

```python
import os
import pandas as pd

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

# Load data
wine_data = pd.read_csv(data_file, sep='|', header=0)

# Print headers
print(wine_data.columns)

def summarize_data(data_set, groupby_col, grouped_col):
    """
    Function for summarizing data
    """
    result = data_set.groupby(groupby_col)[grouped_col].unique()
    return result

# Test out function
print(summarize_data(wine_data, 'variety', 'country'))
```

## 7. Making it interactive

Let's give our user the ability to query the data over and over again. To do this, we'll make use of a `while` loop. A `while` loop in Python is very similar to a `for` loop, except a `while` loop evaluates a logical condition in order to know when to stop.

```python
# Start of loop
while a != b:
    # Do some stuff with a and b
    pass
```

This is useful for getting user feedback. Let's look at this function for asking the user for the columns to use with our `summarize_data()` function:

```python
def get_user_input(data_set):
    """
    Get user input
    """
    # Print headers
    cols = list(data_set.columns)
    print("The data has the following columns:\n")
    for idx, col in enumerate(cols, start=1):
                print(f"  *  Column {idx} - {col}")

    # Get user input
    while True:
        try:
            groupby_col = input("Which column do you want to group by? ")
            grouped_col = input("Which column do you want to be grouped? ")
        except ValueError:
            print("Please enter a valid value!\n")
            continue

        if groupby_col not in cols or grouped_col not in cols:
            print("Please choose valid columns!\n")
            continue
        else:
            break
    
    return groupby_col, grouped_col
```

The first part uses lists like we've done before. The second part combines try-except blocks with if-else blocks to test the user's input. `continue` makes the loop keep going, while the `break` statement causes it to end. We need the `break` statements because `while True` will always evaluate to true, so the loop won't end unless we tell it to! This is a good example of how while-loops can be dangerous if not used carefully.

## 8. Putting it all together

Here is a full-fledged program with some additional functionality. We've added a function to load the data and a gameplay function to see if the user wants to quit.

```python
import os
import pandas as pd

# Set path variables
base_dir = os.getcwd()
data_file = os.path.join(base_dir,'data','wine_reviews.txt')

def load_data(data_file):
    """Load in wine data"""
    try:
        wine_data = pd.read_csv(data_file, sep='|', header=0)

    except FileNotFoundError as e:
        print("File was not found!")
        print(e)
        quit()

    return wine_data

def get_user_input(data_set):
    """
    Get user input
    """
    # Print headers
    cols = list(data_set.columns)
    print("The data has the following columns:\n")
    for idx, col in enumerate(cols, start=1):
                print(f"  *  Column {idx} - {col}")

    # Get user input
    while True:
        try:
            groupby_col = input("Which column do you want to group by? ")
            grouped_col = input("Which column do you want to be grouped? ")
        except ValueError:
            print("Please enter a valid value!\n")
            continue

        if groupby_col not in cols or grouped_col not in cols:
            print("Please choose valid columns!\n")
            continue
        else:
            break
    
    return groupby_col, grouped_col

def summarize_data(data_set, groupby_col, grouped_col):
    """
    Function for summarizing data
    """
    result = data_set.groupby(groupby_col)[grouped_col].unique()
    return result

def gameplay():
    """
    Main gameplay function
    """
    print("Welcome to our data analysis game!\n")
    print("Today we'll be analyzing some wine data\n")
    # Load data
    wine_data = load_data(data_file)

    # Get user input
    while True:
      groupby_col, grouped_col = get_user_input(wine_data)

      # Summarize the data
      print(summarize_data(wine_data, groupby_col, grouped_col))

      try:
        play = input("Keep playing (y/n)? [y] ") or "y"
      except ValueError:
        print("Please enter a valid value")

      if play != "y":
        quit()
      else:
        continue

if __name__ == '__main__':
  gameplay()
```

Congratulations! You've built out an interactive data analysis application using data downloaded from the internet. We've covered a lot of ground, but I hope this gets you excited to continue your Python journey!