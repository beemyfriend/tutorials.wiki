## Table of Contents
1. [Introduction](#introduction)
 2. [Setup](#setup)
  3. [Hello World](#hello-world)
   4. [Ruby functions to get you started](#ruby-functions-to-get-you-started)
2. [Data Types And How To Work With Them](#data-types-and-how-to-work-with-them)
 2. [Numbers](#numbers)
  3. [Strings](#strings)
   4. [Booleans](#booleans)
    5. [Arrays](#arrays)
    6. [Hashes](#hashes)
    7. [Files](#files)
3. [Control Flow](#control-flow)
 2. [Loops](#loops)
  3. [If-Else Statements](#if-else-statements)
   4. [Functions](#functions)
4. [Object-Oriented Programming](#object-oriented-programming)
 2. [Intro to OOP](#intro-to-oop)
  3. [Class and Methods](#class-and-methods)
   4. [Modules](#modules)
    5. [Variables Revisited](#variables-revisited)
5. [Projects](#projects)
 2. [History Project](#history-project)
  3. [Sad Project](#sad-project)
   4. [Frozen Office Project](#frozen-office-project)

## Introduction

This will not be a comprehensive tutorial - we will not learn all the nuances of Ruby. We're not going to spend too much time on any given topic. We're just going to look at some of the basic tools Ruby has to offer, and then we are going to use those basic tools to build a few different projects. You will not learn everything about Ruby by finishing this tutorial. The goal of this tutorial is to show you how easy it is to write 'complex' programs in Ruby. The goal of this tutorial is to inspire you to continue working and learning in Ruby. 

This Tutorial is split into 5 different chapters. The first four chapters are dedicated to exploring the basic tools of Ruby. The final chapter is dedicated to showing different ways we can use those basic tools. 

### Setup

`NEEDS WORK`

Instruction for installing Ruby can be found at: https://www.ruby-lang.org/en/documentation/installation/

Sublime Text is a free text editer that is optimized for programming. A text editer like Sublime is better than using your computer's default text file because it changes the color of your text according to you code. Color changes make it easier to re-read your code. Also, most text-editers have an auto-fill feature that remembers different words you used within the file. Download Sublime at: https://www.sublimetext.com/

Powershell is the command line for Windows. Both Linux and Macs have the Unix command line. When you open up the command line you can look at your current directory (your current folder or location in the computer) by typing `dir` and then pressing `enter`. You can move to a different folder that is located in your current directory by typing `cd folder_name` and then pressing `enter`. `cd` stands for 'change directory'. You can go back to your previous directory by typing `cd..` and then pressing `enter`. You can create a new directory (a new folder) by typing `mkdir folder_name`. `mkdir` stands for 'make directory' and creates a directory (a folder) in you current directory in the command line.

You should make a new folder somewhere that is easily accessible. My command line automatically opens up to `C:\Users\name` but if you want to manually create a folder in you desktop by right clicking on your mouse pad, clicking 'new', and then clicking on 'new folder'. This file will be located in `C:\Users\name\Desktop`. Call the new folder something like 'my_workspace' or 'workspace' or 'whatever'. I refer to this folder as the 'working directory' throughout the tutorial. This folder is where you will put all your code files for this tutorial. 

Advice to anyone on a Windows computer: Windows is sometimes difficult to work with. It may be useful to work online. Cloud9 is an online development environment that puts the text editor and the command prompt on your Browser: https://c9.io/ . There is an IDE called `Ruby in Steel` that I haven't worked with, but I think it is an alternative to Cloud9.

### Following This Tutorial

Each section of this tutorial contains blocks of code. Before doing anything, read the entire block of code. Each block of code begins with a line `# file_name.rb`. You should create a text file with that name. Make sure that the text file is located in your working directory. In the text file you should type each line of code from the code block. Do not copy and paste. By typing in the code you will be forced to spend more time with the code block. It will also help you learn Ruby syntax by using muscle memory. Finally, if you write in a typo, then it forces you to spend even more time looking at the code to figure out where the typo is located. This is all very important for learning to code. 

Once you have written the code, then you should go to the command line and type `ruby file_name.rb`. This is how you run the code. This only works if your current directory is the same directory that you placed your code file. Remember, use `dir` to see what is inside your current directory. Use `cd folder_name` to move to a new directory. Use `cd..` to return to your previous directory.

Again, the order is:

`1. Read the code
2. Create a text-file
3. Type the code. 
4. Run the code. 
5. If the Code does not run, then read the error message and try to find the error in the code.`

### Hello World

In general, programs allow you to interact with your computer. You can input data into the computer, you can read data from the computer, and you can tell your computer to do almost anything with that data. To demonstrate how easy this interaction is with Ruby, we will make a simple 'Hello World' application. Let's open up a new text file, name it 'hello_world.rb', and save it to our working directory.

```ruby
#hello_world.rb

puts("Please say hello to the world")
print('>')
response = gets.chomp()

if response.downcase.include?('hello') 
  puts("The world says '#{response}' back")
else 
  puts("You should say 'hello' to the world...")
end

```

Now open up the command line, go to your working directory, and open 'hello_world.rb' by typing

`ruby hello_world.rb`

Then type a response into the command line and hit the 'enter' key.

We have just made our first program together and it is a pretty complicated program at that. The computer asked us for information, we responded to the computer's request for information, and the computer reacted to our response. 

There is a lot going on in this code. The purpose of this tutorial is for you to understand the basics of Ruby to the point where you can write similar code on your own. But for now, it is important that you realize that we made an interactive program in only 8 lines of code. That is really cool. 
 
### Ruby functions to get you started

Any code written after `#` on a line is not processed by ruby. `#` is often used to write comments to other people who may be reading your code. It can also deactivate a line of code, without deleting the line of code, so that you can see what happens when you get rid of a line of code.

```ruby
#comment.rb

#I am a comment
puts 'Ruby processes this line of code.' + 'And this line of code'
#puts('Ruby does not process this line of code')
puts "Ruby will read this line of code" # + "but Ruby will not read this line of code."

=begin
You can even make multi-line comments 
by putting =begin in the line preceding your comments and =end in the line after your comments
=end

```


`puts()`, `print()`, and `p()` displays information to the console. The main difference between the first two is that `print()` only displays information to the console, while `puts()` displays information to the console and then adds a new line (essentially pressing the `enter` key after displaying to the console). `p()` digs a little deeper and actually inspects the object and displays detailed information about the object.

```ruby
# puts.rb

puts('puts(1)')
puts('puts(2)')
puts('puts(3)')
print('print(1)')
print('print(2)')
print('print(3)')
p(print())
p(puts)
```

Variables store information. They are made by providing a variable name and making it `=` data. A variable can start with any a-z character or A-Z character. It is important to note that variables are case-sensitive so `variableName` is a different variable than `VARIABLEname'. In general, you should not capitalize your variable names. Capitalized variables are considered constants. Constants are just variables that the coder believes shouldn't be changed.

```ruby
# variable.rb

variable1 = 1
variable2 = 2 
puts(variable1 + variable2)

variablename = 'This is one variable'
VariableName = 'This variable does not overwrite the previous variable. It is also considered a constant...'
puts(variablename)
puts(VariableName)
```

`gets()` , `gets.chomp()`, and `gets.strip` are used to get input from someone running your program. These functions need to be stored into a variable if you want to use the information in the future. The main difference between the two functions is that `gets()` contains a new line after the input is entered while `gets.chomp()` deletes the new line. `gets.strip()` deletes any white space before the first character and after the last character. Write the below code into your text editor and save it to your working directory as `gets.rb`:


```ruby
# gets.rb

filler = '....'
puts('The following input will be saved in gets()')
print('>')
regular = gets()

puts('The following input will be saved in gets.chomp()')
print('>')
chomp = gets.chomp()

puts('The following input will be saved in gets.strip()
print('>')
strip = gets.strip()


puts(filler + regular + filler + chomp + filler + strip + filler)

```

Now run the code by typing `ruby gets.rb` into your console. Make sure you are located in your working directory. 

`if-else` statements are used for controlling how a program processes information. We will go into more detail about `if-else` statements in the chapter `Control Flow``, but it is important to know that they can be written:

```ruby
# do not make a .rb file for this

if something happens
  this will happen
else
  something else will happen
end
```


## Data Types And How To Work With Them

### Numbers

Ruby can do anything that your calculator can do. Below is a table of numerical operators:

Symbol | Function | Example
--- | --- | ---
+ | Add | 4 + 2 = 6
- | Subtract | 4 - 2 = 2
* | Multiply | 4 * 2 = 8
/ | Divide | 4 / 2 = 2
** | Power | 4 ** 2 = 16
% | Modulo | 4 % 2 = 0

Let's create a math.rb file and run it to see how these numerical operators work:

```ruby 
#math.rb

puts(20 + 10)
puts(20 - 10)
puts(20 * 10)
puts(20 / 10)
puts(20 ** 10)
puts(20 % 10)
puts(21 % 10)
puts(25 % 10)
puts(25 % 5)

```

This should all look pretty similar, with the exception of the modulo (%) function. What the modulo does is return the remainder of the first number when divided by the second number.

The order of operations with regard to math is no different in Ruby than it is in regular mathmatics. Please look over the below table for a quick review: 

Order | Symbols
--- | ---
First | `()`
Second |  `**` 
Third | `%`
Fourth | `*` and `\`
Fifth | '+' and `-`

Please note that any code in brackets get evaluated first. Also code is evaluated from left to right. If, for any reason, you feel uncertain about how to write a mathematical equation, then please use the brackets to control how the equation gets evaluated. 

Write up the following code, but before you run it in your console, take a guess at what each `puts` statement returns. Try to take a guess and use the above table as a reference.

```ruby
# math2.rb 

puts(5 + 3 *2)
puts(5 + 3 ** 2)
puts(5 * 3 ** 2)
puts(10 * 3 ** 2 / 5)

puts('----')

puts((10 * 3) ** 2 / 5)
puts(10 * 3 ** (2 / 5))
puts((10 * 3) ** (2 / 5))

puts('----')

#using floats
puts(10 * 3 ** (2.0/5))
puts(30 ** (2.0/5))
```

The last two lines of code introduce the float. There are two types of numbers: Integers, which are numbers without decimal points, and Floats, which are numbers with decimal points. Generally, if you work with mathematical operators using just integers, then the result will be an integer. Likewise, if you work with mathematical operators using just floats, then the result will be a float. If you mix the two, then the result will be a float. This is important for two reasons. First, When you are dividing two numbers and you want the result to be a little more precise, you will need to use a float. Integers always return integers so all results will always be rounded. Second, your computer works a lot harder when it processes floats. The second reason is only important when you are working on more advanced programs, but I still think it is worth mentioning. 

### Strings 

Strings are characters and are read literally. They are called in two different ways: with double quotes `""` and single quotes `''`. Before showing examples of strings, it is important to notice that strings called within double quotes are flexible and that strings called within single quotes are literal. Let's go ahead and see the difference:

```ruby
#strings.rb

puts("Five plus five is #{5+5}")
puts('Five plus five is #{5+5}')

musical = 'Little shop of Horrors'

puts("I am currently watching #{musical}")
puts('I am currently watching #{musical}')
```

If you wanted to evaluate an equation within a string, then you need to use double quotes `""`, the equation needs to be placed within a`#{}` and will not be evaluated if single quotes `''` are used. `#{]` also evaluates variables.  

There are a lot of things we can do with a string:

```ruby
# stingmethods.rb

variable = "We can store a string as a variable."
puts(variable)

variable = variable + " We can even add one string to an other using '+'."
puts(variable)

variable = variable << " We can even add one string to an other using '<<'"
puts(variable)

anothervariable = 'We can even reverse a string'.reverse
puts(anothervariable)

onemorevariable = 'yOu CaN cHanGe ThE cAse Or EvEn CaPiTaLizE sTrInGs'
puts(onemorevariable.upcase)
puts(onemorevariable)
puts('..........')
puts(onemorevariable.downcase)
puts(onemorevariable)
puts('..........')
puts(onemorevariable.capitalize)
puts(onemorevariable)
puts('..........')
puts(onemorevariable.swapcase)

#if you want to make changes stick to the original variable, then you will need to put a bang (!) on the method
puts(onemorevariable.upcase!)
puts(onemorevariable)
puts('..........')
puts(onemorevariable.capitalize!)
puts(onemorevariable)
puts('..........')
puts(onemorevariable.swapcase!)
puts(onemorevariable)

#You can change a float to a string and an interger into a string. The reverse can also be done
p(111.to_s)
p('111'.to_i)
p(11.0.to_s)
p('11.0'.to_f)

#You can see if a string includes a substring

puts('hello my baby'.include?('baby'))
puts('hello my baby'.include?('darling'))

#You can replace a substring with a different substring

x = 'hello my baby'
puts(x.gsub('baby', 'darling'))
puts(x)
puts(x.gsub!('hello', 'goodbye'))
puts(x)

```

There is a neat trick for strings. The backslash `\` ads a special function to some characters within a strinig.  Below are some escape sequences that allow you to use special characters:

Sequence | Effect
--- | ---
\n | Adds a new line to the string
\t | Adds a tab to the string
\s | Adds a space to the string
\' | Shows a single-quote in a single-quoted string
\" | Shows a double-quote in a double-quoted string

```ruby
# escape.rb

puts("Why doesn't this double quoate \" stop the string halfway?")
puts('Why doesn\'t this single quote do the same?')
puts("\tIs how you make a tab happen")
puts("\t\tIs how you make two tabs happen")
puts("Sometimes you will need to add a \nnewline to string")
puts("In the off chance you need to use a backslash before a normally escaped character you can use a backslash \\t \\n")

```

A close relative of the string is the symbol. While strings are identified by quotation marks `''` and `""`, symbols are identified by a colon `:`. Symbols are a little more efficient than strings because they never change. They can be useful for Hashes (which we will learn about shortly). We will use the `.object_id` method to show that everytime a string is written, it creates a new object. Every time a symbol is written, it shows the same object.

```ruby
# symbols.rb

p(:hello.object_id)
p('hello'.object_id)
p('hello'.object_id)
p(:hello.object_id)
p(:hello.object_id)
p('hello'.object_id)

```


### Booleans

Simply put, booleans are variables that either return `true` or `false`. Booleans are really important for control flow, which we will talk about in the next chapter. Below are the tools you would use to find out if an equation is `true` or `false`:

Symbols | Effect
--- | ---
`a == b` | Returns `true` if `a` and `b` are the same.
`a != b` | Returns `true` if `a` and `b` are not the same.
`a < b` | Returns `true` if `a` is less than `b`.
`a > b` | Returns `true` if `a` is greater than `b`.
`a <= b` | Returns `true` if `a` is less than or equal to `b`.
`a >= b` | Returns `true` if `a` is less than or equal to `b`.
`a | b` | Returns `true` if either `a` or `b` are `true`.
`a & b` | Returns `true` only if both `a` and `b` are `true`.

Let's see how we can use boolean operators to create booleans (`true` or `false`):

```ruby
# boolean.rb

a = 5
b = 10
puts("a == b: #{a == b}")
puts("a != b: #{a != b}")
puts("a < b: #{a < b}")
puts("a > b: #{a > b}")
puts("a <= b: #{a <= b}")
puts("a >= b: #{a >= b}")

#let's combine mathmatical operators with boolean operators
puts("b % a == 0: #{b % a == 0}")
puts("a + b == 15: #{a + b == 15}")
puts("a - b >= 0: #{a - b >= 0}")

puts(true | false)
puts(true & false)
puts(true & true)
puts((a==5) | (b==5))
puts((a==5) & (b==5))
```

There are even boolean operators used to compare booleans. And `&` only returns `true` if the two booleans it compares are both `true`. Or `|` only returns `false` if the two booleans it compares are both `false`. Not '!(boolean)` returns the opposite boolean.

The boolean operators we used above are just the basic boolean operators found in most programming languages. Ruby has some amazing booleans in addition to the basic ones we've shown, most of them end with a question mark `?`. Below we will get just a taste of some of the cool booleans Ruby has to offer:

```ruby
# boolean2.rb

string = 'This is just a normal, boring, string'

# does variable string include the sub-string 'just'?
puts("string.include?('just'): #{string.include?('just')}") 
puts("string.clear?: #{string.empty?}")

```

### Arrays

We use arrays to hold and store information. Arrays are variables that can store numbers, strings, booleans, and even other arrays. Arrays are variables created with square brackets `[]` and can contain nothing, one thing, or multiple things as long as they are seperated by a comma `,`. 

```ruby
# array.rb

anArray = [] # First we create an empty array

anArray[0] = 'The first item in the array' # We can put objects in the array by assigning the object to an index
p(anArray)

anArray << 'The second item in the array' # We can also put an object at the end of an array by using '<<'
p(anArray)

anArray[5] = "I'm an item in the array. Where am I?" # what happens when we put an object out of sequence?
p(anArray)

p(anArray.count) # You can call functions on arrays. For example, you can count how many objects are in an array. Fyi, nil is an object.
p(anArray.compact) # Some functions can clean arrays, like 'compact' which removes all nil values.

p(anArray) # Don't forget that the functions alone do not change the arrays. They only show you what can be done to an array.

# anArray = anArray.compact #if you want to change the original array you can do this
anArray.compact!  # but an even cooler way to do is by using the bang '!' method. Add '!' at the end of certain functions to change the original array.
p(anArray) 
```

Things inside of an array can be called by puting their index number in square brackets after the array's name `nameOfArray[index_number]`. It is important to note that ruby is a 0-index language, that is,  the first item in array is located at index `0` and the second item in the array is located at index `1`. Let's play around with arrays:

```ruby
# arrayinfo.rb

anArray = ['first is the worst', 'second is the best', 'third is the one with the hairy chest']
# There are a lot of ways to pull information from arrays

puts(anArray[0])
puts(anArray.first)
puts(anArray[0] == anArray.first)

puts(anArray[-1])
puts(anArray.last)
puts(anArray[-1] == anArray.last)

# Because Ruby is 0-index, the last item in an array is the total number of items in the array minus 1. 
puts(anArray[anArray.length-1])
puts(anArray.last == anArray[anArray.length - 1])
puts(anArray[anArray.length])

# You can even put an array within an array
newArray = ['something new', 'something used', 'something borrowed']
anArray << newArray
p(anArray)

# You can call items from an array that is within an array by 
p(anArray[-1][2])
p(anArray.last[2])
puts(anArray.last[2] == anArray[-1][2])

# You can put all the objects on the same level on an array by flattening
p(anArray.flatten)
p(anArray)

#ruby doesn't change the original object unless you explicitly tell it to with a bang!
p(anArray.flatten!)
p(anArray)

# You can  add and subtract arrays
first = ['1', '2', '3', '4']
second = ['one', 'two', 'three']
combined = first + second
p(combined)
subtracted = combined - first
p(subtracted)

combined.reverse!
p(combined)
combined.sort!
p(combined)

#You can split a string into an array by telling Ruby how to seperate the substrings
lyrics = 'Working 9 to 5, what a way to make a living. Barely, getting by, always taking and no giving'
words = lyrics.split(' ')
p(words)

#You can join the objects into an array to make a single string if you tell Ruby how to combine the objects
lyrics2 = words.join('_')
puts(lyrics2)
```

### Hashes

Hashes are very similiar to arrays, but while items in an array are indexed with numbers, items in hashes are indexed with strings or symbols. Hashes are created by using curly brackets `{key => value}`  where the `key` refers to a string that is used to index a variable and `value` refers to the value being called. Once a hash is created, you can call the hash by `nameOfHash['key']`. If a hash is already created, then you can add a new key-value pair or edit an already existing one by `nameOfHash['key'] = value`

```ruby
# hashes.rb

aHash = {'title' => "Introduction to Ruby", 'author' => 'BeMyFriend', 'published' => "August 19, 2016" }
p(aHash)
puts(aHash['title'])

aHash['numChapters'] = 0
p(aHash)

aHash['numChapters'] = 5
p(aHash)

# like most things in ruby, there are many ways to create a hash
# here is an example of a hash created with backward symbols and called with normal symbols

newHash = {name: "bugs", species: 'rabbit', diet: 'carrots'}
p(newHash)
puts(newHash[:name])
puts(newHash[:diet])
puts(newHash[:species])

# You can give a hash a default value by first using the .new method. 
#A key that is undefined will return the default value. But will not be added to the hash

otherHash = Hash.new('this is the default value')
p(otherHash)
p(otherHash[:something])
p(otherHash)

```


## Control Flow
`Need to find a place to discuss local variables, instance variables, global variables, and class variables...`
### Loops

Sometimes you want to process multiple objects. Ruby makes this easy to do with loops. `for` loops are the standard looping mechanism for most languages. They except an iterator and an object containing multiple objects. An iterator is a variable that represents each object within the object.

```ruby
# loops.rb

#for loops within an array. the 'i' is the iterator. The iterator represents each item of the array.

for i in [1, 2, 3] do 
  puts(i)
end

array = ['one', 'two', 'three']

for i in array do 
  puts(i.upcase)
end

# The 'do' in for loops is optional

for i in array
  puts(i.capitalize)
end

# you can put for loops within other loops!

for i in array 
  i.upcase!
  
  for j in array 
    print(j + ' ')
  end
  
  puts()
end  

# the iterator doesn't have to be 'i'. It can essentially  be anything

for |name| in ['can be anything', 'the name of the iterator doesn't have to relate to the actually content', 'lady gaga', 'I put a name in anyway...']
  puts(name)
end
```

An alternative `for` loops are `each` loops

```ruby
# each.rb

[1, 2, 3].each do |num|
  puts(num ** 2)
end

puts('...')

array = ['ONE', 'TWO', 'THREE']
hash = {key1: 'first value', key2: 'second value'}

array.each do |item| 
  puts('count: ' + item)
end

puts('...')
#Hashes need an iterator for both the keys and the values

hash.each do |key, value|
  puts("#{key}: #{value}")
end
  
puts('...')
# you can put each loops within other loops

array.each do |i|
  i.downcase!
  
  array.each do |k|
    print(k)
  end
  
  puts()
end
```

`each` loops can be written in curly bracket `{}` notation where `do` is replaced with `{` and `end` is replaced by `}`. curly bracket notation is best used when the `each` loop can be easily written in one line. 

```ruby
# bracket.rb

[1, 2, 3].each { |i| puts(i ** 2)}

array = ['ONE', 'TWO', 'THREE']
hash = {key1: 'first value', key2: 'second value'}

array.each {|i| puts('count: ' + i)}
hash.each {|k,v| puts("#{k}: #{v}")}
```

If you want to do something a certain number of times, then you can use the `.times` method. This method doesn't need an iterator.

```ruby
# times.rb

3.times { puts ("I'm hungry...")}

x = 0

4.times do 
  x = x + 100
  puts(x)
end

```

Range of numbers can also be useful for loops. Ranges can produce either numbers or letters in sequential order. There are two type of ranges: inclusive ranges  `..` and  exclusive ranges `...`. The main difference is that the inclusive ranges include the last number listed and exclusive ranges do not include the last number listed.

```ruby
# range.rb

(1..3).each { |i| print(i.to_s + ' ')}
puts()
(1...3).each { |i| print(i.to_s + ' ')}
```

`while` and `until` loops are also possible. They both accept a boolean equation and run until the boolean equation is no longer true (`while`) or when the boolean equation is no longer false (`until`). Be very careful when using `whie` and `until`loops because it is really easy to make an infinite loop (a loop that never ends and eventually crashes). It is advisable to avoid them if  you can. 

```ruby
# while.rb

x = 0

while x < 10 
  x = x + 1
  puts(x)
end

until x == 0
  x = x -1
  puts(x)
end

```

### If-Else Statements

`if-else` statements are used to control how the computer responds to an input. You can use them in loops.

```ruby
#ifelse.rb

x = 5

if x == 5 
  puts('X equals 5')
else
  puts('X does not equal 5')
end


(1..10).each do |i|
  if (i % 2) == 0
    puts("#{i} is an even number.")
  else
    puts("#{i} is an odd number.")
  end
end

x = ['John is a friend.', 'Jesse is a foe.', 'Jacob is a friend', 'Jared is a foe']
friends = []
foes = []

x.each do |person|
  if person.include?('friend')
    friends << person
  else 
    foes << person 
  end
end

p(friends)
p(foes)

```

`elsif` adds an extra layer of control to the `if-else` statements. Where `if-else` statements can only confirm whether a condition is met or not, an `elsif` statement can confirm if multiple conditions were met or if none of them were met. It's important to know that `if-else` statements and `elsif` statements are read from top to bottom and that Ruby stops reading the statement when a statement is `true`

```ruby
# elsif.rb


(1..10).each do |i|
  if (i % 2 == 0) & (i % 3 == 0)
    puts("#{i}: fizzbuzz")
  elsif i % 2 == 0
    puts("#{i}: fizz")
  elsif i % 3 == 0
    puts("#{i}: buzz")
  else
    puts("#{i}: nothing special...")
  end
end

x = ['lassie is a dog', 'jynk is a cat', 'catdog is both a cat and a dog', 'courage is a cowardly dog', 'felix is a magical cat', 'dumbo is an elephant']
cats = []
dogs = []
mixed = []

# if no else statement is provided, then nothing happends to inputs which return false for all of the elsif statements

x.each do |i|
  if (i.include?('cat')) & (i.include?('dog'))
    mixed << i
  elsif i.include?('cat')
    cats << i
  elsif i.include?('dog')
    dogs << i
  end
end

p(cats)
p(dogs)
p(mixed)
```

If you have a simple `if-else` statement, then you can write the statement in one line. The below method of writing `if-else` statements is known as the ternary operator. It can be read as `(if statement is true) ? (then this) : (else this)`

```ruby
# ternary.rb

(1..10).each do |i|
  i % 2 == 0 ? puts("#{i}: is even") : puts("#{i}: is odd")
end

vowels = ['a', 'e', 'i', 'o', 'u']
aString = "How many vowels are in this string?"
numVowels = 0
numNonVowels = 0

(0...aString.length).each do |i|
  vowels.include?(aString[i]) ? numVowels = numVowels + 1 : numNonVowels = numNonVowels + 1
end

puts(numVowels)
puts(numNonVowels)

# Ruby has short cuts for a lot of frequently used functions. x = x + 1 can be rewritten as x += 1
# .nil? can be used to see if something exists or not

lyrics = "life goes on nothing is free longing for used to be"
letters = lyrics.split('')

letter_count = {}

letters.each { |i| letter_count[i].nil? ? letter_count[i]=1 : letter_count[i] += 1 }

p(letter_count)

```

### Functions

Up to this point, we have only been working with code blocks, which are lines of code that can only be used once. We will now learn how to make functions, which are lines of code that can be called multiple times. Functions are created by defining the function's name with `def`, by writing a block of code in the subsequent lines, and then by ending with `end`. The function is called by entering the function's name.

```ruby
# functions.rb

def helloFunction
  puts('Hello!')
end

helloFunction

helloFunction

helloFunction
```

functions can have arguments. The arguments can have any variable name:

```ruby
# funcvar.rb

def fizzbuzz(x)
  if (x % 2 == 0) & (x % 3 == 0)
    puts("#{x}: fizzbuzz")
  elsif x % 2 == 0 
    puts("#{x}: fizz")
  elsif x % 3 == 0
    puts("#{x}: buzz")
  else
    puts("#{x}: nothing special...")
  end
end

fizzbuzz(2)
fizzbuzz(3)

[6, 9, 12, 15, 16, 18].each do |i|
  fizzbuzz(i)
end

```

functions can receive multiple arguments:

```ruby
# multarg.rb

def sayItAgain(statement, repetitions)
  repetitions.times {puts(statement)}
end

sayItAgain('Coding in Ruby is so much fun!', 5)
sayItAgain('Chunky bacon', 10)
```

Functions can receive an undefined number of arguments by preceding the argument name with an asterisk `*`. The argument begining with an asterisk will be stored as an array.

```ruby
# undefined.rb

def shoppingList(*items)
  p(items)
  string = "I need to buy:"
  (0...(items.length - 1)).each {|i| string << " #{items[i]}," }
  string << " and #{items[items.length-1]}"
  puts(string)
end

shoppingList('apples', 'bread', 'milk')


```

functions can have arguments with default values: 

```ruby
# default.rb

def loveIt(shoulda = 'put a ring on it')
  puts("If you liked it, then you should have #{shoulda}")
end

loveIt
loveIt('listen to what s/he had to say')
loveIt('told him/her how much you care for him/her.')
loveIt('explained that giving into the social construct of marriage would only cheapen the relationship you have with him/her and that there are thousands of better ways to demonstrate your commitment to eachother.')
loveIt

```

### Files

So, files aren't necessarily a type of control flow, but you need to understand control flow to work with them. Working with files is crucial. Ruby has a bunch of useful functions for creating and working with files. 

```ruby
#files.rb

# you can open create a file using File.new(name_file, command)

my_file = File.new('my_first_file.txt', "a+")

# files are opened once created. They need to be closed when you are done.
my_file.close


#You can read everything in a file at once
File.read("hashes.rb")

#you can make an array of each line of text
array = File.readlines("hashes.rb")

# you can write in a file. If you use curly brackets when writing, then you do not need to explicitly close the file
File.open("new_file.txt", 'a+') { |file| file.write("here is some new text"}
File.open("new_file.txt", 'a+') { |file| file << "hello\n" + "Here is some new\n" + "\t\ttext"}

# if you really wanted to, then you can delete files
# File.delete("new_file.txt")


```


## Object-Oriented Programming

### Intro to OOP

Everything in Ruby is an object. All objects in Ruby have a class, which is a category for the object. The class defines the all the common properties of the different objects belong to it. Properties that a class define includes both data and procedures to manipulate that data. There is a class hierarchy, in which a sub-class inherits all the properties of a parent-class. A sub-class can only have one parent-class, while a parent-class can have many sub-classes. While each class can only inherit from one parent class, we can use modules to add properties to a class that are not included in its parent-class. Modules are a way of grouping method's, classes, and constants while allowing for cleaner and less repetitive code. 

### Class and Methods

All objects in Ruby belong to a class. A class defines what kind of data an object stores and how the object behaves. Classes are defined by entering `class` followed by a capitalized variable name. Data is entered into the subsequent lines and is finished with an `end` . Functions written within a class are known as methods. They can be called by appending `.function_name` at the end of the class object. 

```ruby
# class.rb

class Animal
  def give_name(name)
    @name = name
  end
  
  def information
    puts("This animal's name is #{@name}")
  end
end 

tiger = Animal.new
tiger.give_name('tony')
tiger.information

pooh = Animal.new
pooh.give_name('winnie')
pooh.information

```

use `initialize` to enter defining information for an object within a class:

```ruby
# initialize.rb

class Animal
  def initialize(species, habitat)
    @species = species
    @habitat = habitat
  end
  
  def information
    puts("This animal is a #{@species} and lives in the #{@habitat}")
  end
end

dumbo = Animal.new('elephant', 'circus')
dumbo.information

bugs = Animal.new('bunny', 'tv')
bugs.information

```

You can control what information can be edited with `attr_writer` and what information can be retrieved with `attr_reader`:

```ruby
# readwrite.rb

class Animal
  attr_reader :species
  attr_writer :habitat

  def initialize(species, habitat)
    @species = species
    @habitat = habitat
  end
  
  def information
    puts("This animal is a #{@species} and lives in the #{@habitat}")
  end
end

mickey = Animal.new('mouse', 'tv')
mickey.information

mickey.habitat = 'Disney World'

# We can read the new habitat in a function we created that refers to @habitat
mickey.information 

# We can read species, but we can not change it
puts(mickey.species)
```

If you want to both read and write information for a particular variable, then you can use `attr_accessor`

```ruby
# accessor.rb

class Animal
  attr_accessor :species, :habitat

  def initialize(species, habitat)
    @species = species
    @habitat = habitat
  end
  
  def information
    puts("This animal is a #{@species} and lives in the #{@habitat}")
  end
end

mickey = Animal.new('mouse', 'tv')
mickey.information
mickey.habitat = 'Disney World'
puts(mickey.habitat)
mickey.species = 'cartoon'
puts(mickey.species)
mickey.information 
```

if you want all objects of a class to share the same, potentially changing variable, then you need to name a variable with two ``@@`. Class variables must be referred to in a method in order to be read. 

```ruby
# classvar.rb

class Animal
  attr_accessor :habitat, :species
  
  @@num_animals = 0

  def initialize(name, species, habitat)
  	@name = name
    @species = species
    @habitat = habitat
    @@num_animals = @@num_animals + 1
  end

  def frac_animals
  	puts("#{@name.capitalize} is one out of #{@@num_animals} animals in our program")
  end
end

mickey = Animal.new('mickey','mouse', 'Disney')
mickey.frac_animals
pluto = Animal.new('pluto', 'puppy', 'Disney')
pluto.frac_animals
mickey.frac_animals

```

One class can inherit the features of another class. A subclass can inherit from another class by `subclass < class`

```ruby
# inherit.rb

class Animal
  attr_accessor :name
  
  @@num_animals = 0

  def initialize(name)
  	@name = name
    @@num_animals = @@num_animals + 1
  end

  def frac_animals
  	puts("#{@name.capitalize} is one out of #{@@num_animals} animals in our program")
  end
end

class Dog < Animal
  def initialize(name)
  	super
  end

  def talk 
  	x = rand(1...3)
  	if (x == 1) 
  		puts("#{@name.capitalize} says 'Bark!'")
  	else
  		puts("#{@name.capitalize} says 'Hooooowwwl!'")
  	end
  end
end

lassie = Dog.new('lassie')
lassie.talk
lassie.frac_animals

yeller = Dog.new('old yeller')
yeller.talk
yeller.frac_animals

```

If you want to call information from a class without creating a new object, then you can prefix `self.method` to a method within a class:

```ruby
# self.rb

class Animal
  attr_accessor :habitat, :species
  
  @@num_animals = 0
  @@list_animals = []

  def initialize(name)
  	@name = name
    @@num_animals = @@num_animals + 1
    @@list_animals << name
  end

  def frac_animals
  	puts("#{@name.capitalize} is one out of #{@@num_animals} animals in our program")
  end

  def self.total
  	puts("There are #{@@num_animals} animals in in this program")
  end

  def self.list
  	p(@@list_animals)
  end
end

Animal.total
Animal.list 

wishbone = Animal.new('wishbone')

wishbone.frac_animals

Animal.total
Animal.list

clifford = Animal.new('clifford')

clifford.frac_animals

Animal.total
Animal.list
```

### Modules

Modules can be used to store information and functions that you plan on using a lot, but don't want to write over and over again.

```ruby
# translator.rb

module Translator
  English2Spanish = {
    'hello' => 'hola',
    'goodbye' => 'adios',
    'bathroom' => 'bano',
    'where' => 'donde',
    'is' => 'esta',
    'the' => 'el',
    'thanks' => 'gracias'
  }

  Spanish2English = {
    'amor' => 'love',
    'me' => 'I',
    'duele' => 'hurt',
    'tanto' => 'alot',
    'es' => 'it is',
    'una' => 'a',
    'tortura' => 'torture',
  }

  def translate(string, languages = English2Spanish)
    x = string.split(' ')

    (0...x.length).each do |i|
      if !languages[x[i]].nil?
        x[i] = languages[x[i]]
      end
    end

    x = x.join(' ')
    x
  end
end

include Translator

x = translate('hello where is the bathroom')
puts(x)
y = translate('aye amor me duele tanto', Spanish2English)
```

As long as your files are in the same directory, then you can use modules from different files. This makes it easier to keep your code clean and your files small:


```ruby
# require.rb

require_relative 'translator'

x = translate('thank you goodbye')
puts(x)
y= translate('es una tortura perderte', Spanish2English)
puts(y)

```

Modules can be used to distinguished between two functions or two constants that have the same name. Module methods must be defined by using `def self.method_name`, and constants must be capitalized. You can call a constant from a module by typing `Module::Constant` 

```ruby
# constants.rb

module English
  def self.curse 
    x = rand(0..2)

    if x == 0
      return '?#@&%!'
    elsif x == 1
      return 'Bleep!'
    else 
      return 'Expletive deleted'
    end
  end

  Job = "A job is something I am looking for."
end

module Bible
  def self.curse
    x = rand(0..2)

    if x == 0
      return 'Now there is lice everywhere...'
    elsif x == 1
      return "Wait, this isn't water, this is blood!"
    else
      return 'The weather channel says that we can expect thunderstorms, with %100 chance of hale and fire'
    end
  end

  Job = "Job is a guy who said '#{English.curse}' to God..."
end

puts(English.curse)
puts(Bible.curse)

puts(English::Job)
puts(Bible::Job)
        
```

### Variables Revisited

Name begins with | Variable type | Use
--- | --- | ---
`$` | Global variable | Can be written and called anywhere in the code file
`@` | Instance variable | Can be written anywhere, can only be called at same level or higher 
`[a-z]` or `_` | Local variable | Must be written and called on the same level
`[A-Z]` | Constant | Can be written and called anywhere. Should not be changed, but can be coerced if necessary.
@@ | Class variable | Written where class is defined. Called from within a class. 

## Projects

### History Project

`Need to break this up into smaller chunks to explain why I'm writing the code this way. Need a slower progression. Also, need to add a testing\refractoring section to this project. Also, add comments to code to make logic clear.`

I have recently developed an interest in Chile -  a skinny looking country in South America. I don't know why I care about this country - I actually know nothing about it - but it think it might be a place worth learning about. I'm told that history is pretty important, so maybe I should do some research on the country's history. 

Let's plan out how we can use code to help us study a country's history:

```ruby
#webscraping uses a gem. This tutorial avoids gems.
1. Find out about a country's historical information by going to wikipedia.
2. Find a list of potentially interesting historical information.
3. Store information in a module so we can use this information in future code
4. Create a hash for each historical list that we find interesting
5. Create a method to access that information cleanly.

```

```ruby
# history_project.rb

#Module's are useful for storing information long term. 
#Keep all related information in a module, then  'require' and 'include' the module in code where the information
#could be useful
module ChileHistory
        
        #Hashes should be the go-to method of storing listed information
        #especially if the list contains multiple variables.
	PresidentInfo = {
		'Salvador Allende' => {party: 'Socialist Party', began: 1970, ended: 1973},
		'Augusto Pinochet' => {party: 'Military', began: 1983, ended: 1990},
		'Patricio Aylwin' => {party: 'Christian Democratic Party', began: 1990, ended: 1994},
		'Eduardo Frei Ruiz-Tagle' => {party: 'Christian Democratic Party', began: 1994, ended: 2000},
		'Ricardo Lagos' => {party: 'Party for Democracy', began: 2000, ended: 2006},
		'Michelle Bachelet first-term' => {party: 'Socialist Party', began: 2006, ended: 2010},
		'Sebastian Pinera' => {party: 'National Renewal', began: 2010, ended: 2014},		
		'Michelle Bachelet second-term' => {party: 'Socialist Party', began: 2014, ended: 'the present day'}

	}

        #If a particular hash becomes too big, then it would be impractical to read all the keys in the hash
        #A more practical way to get information, is to input a name, and see if there is a key that matches that name
        #let's make a list of names so we know if an input matches a name on the list

	PresidentNames = []
	PresidentInfo.each { |k,v| PresidentNames << k } 

        #Now, let's make a function that picks a matching name from the list
	def select_president(name)
		@selected = []

		def recieve_input(input, array)
			array.each do |i|
				if i.downcase.include?(input)
					@selected << i
				end
			end
		end

		recieve_input(name.downcase, PresidentNames)

		if @selected.length == 0
			puts("There are no presidents that match #{name}")
			puts("Please choose again:")
			print('>')
			again = gets.strip
			select_president(again)
		elsif @selected.length > 1
			puts("The following are presidents that match #{name}: #{@selected}.")
			puts("Please be more specific.")
			print('>')
			again = gets.strip
			select_president(again)
		else
			president = PresidentInfo[@selected[0]]
			puts("#{@selected[0]} was president from #{president[:began]} to #{president[:ended]} and was part of the #{president[:party]} ")
		end
	end
end

include ChileHistory

puts('Choose a president:')
puts('>')
input = gets.strip
select_president(input)

```

UGH!!!! I actually hate history. Looking up a country's history is BORING! I understand history's importance, but I really hate doing historical research. Luckily, I have a good friend who is a history buff. He loves to read about and talk about the past. I asked him if he wanted to fill in my `ChileHistory` module, and he gave me a wierd look. He doesn't really know what a `module` is and, in fact, he really has no interest in coding. So we are two very different people: I love coding, but hate history and he hates coding, but loves history. Can we both do what we love, avoid what we hate, and somehow work together on making a `ChileHistory` module?

ABSOLUTELY!

I am going to make a program that asks him certain questions (in plain english) and figures out how to use his answers to make a module. In essence my program will take his `boring-english` response and convert it into `Ruby` code!

```ruby
#inconsistent with other examples, but works
# create.rb

def create_rb(file_name)
	def presidential_prompt
		puts("What is the president's name?")
		print('>')
		name = gets.strip
		puts("What was this president's party?")
		print('>')
		party = gets.strip
		puts("In what year did #{name} become president?")
		print('>')
		began = gets.strip
		puts("In what year did #{name} leave the presidency?")
		print('>')
		ended = gets.strip

		@to_write << "'#{name}' => party: '#{party}', began: '#{began}', ended: '#{ended}',"

		puts("Do you want to enter another president's information?")
		puts("type 'yes' or 'no'")
		print('>')
		answer = gets.strip

		answer == 'yes' ? self.presidential_prompt : return
	end

	File.open(file_name, 'a+') do |i|
		puts("What country do you want to make a Module for?")
		p('>')
		country_name = gets.strip.gsub(" ", "").capitalize
		i << "module " + country_name + "History\n"  << "\t" + country_name + 'Presidents = {'
		@to_write = []
		presidential_prompt
           #get rid of last comma in hash. Would cause an error in the created module
           @to_write.last.chop!
		@to_write.each {|j| i << ("\t\t" + j + "\n")}
		i << "\t}\n" << "end"
	end
end

puts("What will we call this file?")
print('>')
input = gets.strip
create_rb(input)
```

My friend is pumped! He just made a beautiful and informative historical document! But he mentioned how my code was a little bit limiting. What if he wanted to add more information. What if he wanted to add historical data on wars? I scratched my head a little bit and came up with this:

```ruby
#output could be cleaner with regards to indentation and newlines, but is a-ok
# create2.rb

def history_rb(file_name)
	def presidential_definition
		@to_write << "\t" + @country_name + "Presidents = {\n"
		presidential_prompt
	end

	def war_definition
		@to_write << "\t" + @country_name + "Wars = {\n"
		war_prompt
	end


	def presidential_prompt
		puts("What is the president's name?")
		print('>')
		name = gets.strip
		
		puts("What was this president's party?")
		print('>')
		party = gets.strip
		
		puts("In what year did #{name} become president?")
		print('>')
		began = gets.strip
		
		puts("In what year did #{name} leave the presidency?")
		print('>')
		ended = gets.strip

		@to_write << "\t\t'#{name}' => party: '#{party}', began: '#{began}', ended: '#{ended}',"

		puts("Do you want to enter another president's information?")
		puts("type 'yes' or 'no'")
		print('>')
		answer = gets.strip

		answer == 'yes' ? self.presidential_prompt : @to_write[-1].chop!

		@to_write << "\t}\n"

		create_constant
	end

	def war_prompt
		puts("What is the war called?")
		print('>')
		name = gets.strip

		puts("Who was the war fought against?")
		print('>')
		opponents = gets.strip

		puts("What year did #{name} begin?")
		print('>')
		began = gets.strip

		puts("What year did #{name} end?")
		print('>')
		ended = gets.strip

		@to_write << "\t\t'#{name}' => opponents: '#{opponents}', began: '#{began}', ended: '#{ended}',"

		puts("Do you want to enter information about another war?")
		puts("type 'yes' or 'no'")
		answer = gets.strip

		answer == 'yes' ? self.war_prompt : @to_write[-1].chop!

		@to_write << "\t}\n"

		create_constant
	end

	def create_constant
		options = ['Presidents', 'Wars', 'None']
		display_options = ''
		(0...options.length).each { |i| display_options << "#{i}: #{options[i]}, "}
		puts("You can make constants for: #{display_options}")
		puts("Please enter the number that corresponds to the constant you want to make")
		print('>')
		constant = gets.strip.to_i

		if constant == 0
			presidential_definition
		elsif constant == 1
			war_definition
		else 
			return
		end
	end

	File.open(file_name, 'a+') do |i|
		puts("What country do you want to make a Module for?")
		print('>')
		@country_name = gets.strip.gsub(" ", "").capitalize
		
		i << "module " + @country_name + "History\n"  
		
		@to_write = []
		create_constant
		
		@to_write.each {|j| i << (  j + "\n")}
		i <<  "end"
	end
end

puts("What will we call this file?")
print('>')
input = gets.strip
history_rb(input)
```

We went back and forth for a while. I would make some new code for him to use, he would then ask me to add another constant or variable, and then I would end up writing new code for him. It was a pretty inefficient process. I realized after a while, that the problem was that I just didn't know enough history to anticipate all the possible constants and variables. My friend, the history genius, would need to give me a big list of constants and variables to make this more efficient...but you know what? I began to see a pattern with all the constants and variables. Maybe there is a way to make more efficient code...

```ruby
=begin
	
1. choose name of file
2. choose what needs to be defined
  a. Country 
  b. Define multiple hash constants (.capitalize)
    i. select_constant should automatically be created
  c. Define Keys for those hashes.  
3. Create a loop to populate that data. 
  a. a string recieves all the data input. 
  b. a counter will help determine the spacing and new lines of each lilne. 
=end

def create_history(file_name)
  
  #We will fill this variable with different key-value pairs. 
  #The key will be the constant name
  #The value will be an array that of variables that define the key constant
  @constants = {}
  @options = []
  @display_options = ""
  
  #Constants need to be capitalized
  def create_constant
  	puts("What historical fact needs to be recorded?")
  	print(">")
  	constant = gets.strip.capitalize
  	
  	#The user might want to input more than one constant
  	#We will loop until the user input is 'none'
  	until constant.downcase == 'none'
	  	variables = []
	  	puts("What is one variable that defines #{constant}?")
	  	print(">")
	  	variable = gets.strip.downcase
	  		
	  		#The user might want to input more than one variable for the constant
	  		#This will loop until the user input is 'none' 
		  	until variable.downcase == "none"
		  		variables << variable
		  		puts("What is another variable that defines #{constant}?")
		  		puts("If there is no other variable, then please type 'none'")
		  		print('>')  
		  		p(variables)	
		  		variable = gets.strip.downcase

		  	end	

	  	@constants[constant] = variables

	  	puts("What other historical fact needs to be recorded?")
	  	puts("If there is no other fact, then please type 'none'")
	  	print(">")
	  	p(@constants)
	  	constant = gets.strip.capitalize

    end

    #We want to create an index of Constants 
    @constants.each {|k,v| @options << "#{k}"}
    @options << 'None'
    #We want to show the user the index of Constants.
    #The number of the index makes it easier to choose the Constants by avoiding typos 
    (0...@options.length).each {|i| @display_options << "#{i}: #{@options[i]}, "}

  end
  
 

  # This is the prompt asking the user what Constant s/he wants to work with
  def constant_prompt
    puts("What fact do you want to record?")
    puts("Please type the number that corresponds to the fact that you want to record.")
    puts("#{@display_options}")
    print(">")
    gets.strip
  end


  #To keep the output of this program clean, we will keep a record of all tabs
  @tab_counter = 0

  #Once constant is selected, the variables for the constant are showed
  def fill_fact(key)
    fact_input = []

    puts("This #{key} is called:")
    print(">")
    fact_input << gets.strip.capitalize
    
    @constants[key].each do |i|
    	puts("#{fact_input.first} has a #{i} of:")
    	print(">")
    	fact_input << gets.strip
    end

    line_of_code = "'#{fact_input.first}' => {\n" 
    @tab_counter += 1

    (1...fact_input.length).each do |i|
	    @tab_counter.times { line_of_code << "\t"}
	    line_of_code << "'#{@constants[key][i-1]}'" + "\s=>\s" + "'#{fact_input[i]}',\n"
     end

    #get rid of last comma and new line
    line_of_code.chop!.chop!
    line_of_code << "\n"
    @tab_counter.times {line_of_code << "\t"}
    line_of_code << "},\n"
    @tab_counter -= 1
    line_of_code
  end


  def control_flow 
  	create_constant
  	@chosen_constant = constant_prompt.to_i
  	@to_write = ''
	until @chosen_constant == (@options.length - 1)
  		@tab_counter += 1
  		@tab_counter.times { @to_write << "\t"}
  		@to_write << "#{@options[@chosen_constant]} = {\n"
  		@stay_on_constant = ''
  		until @stay_on_constant == 'no'
  			@tab_counter += 1
  			@tab_counter.times { @to_write << "\t"}
  			@to_write << fill_fact(@options[@chosen_constant])
  			puts("Do you want to keep working on #{@options[@chosen_constant]}?")
  			puts("Type yes or no:")
  			print(">")
  			@stay_on_constant = gets.strip.downcase
  			@tab_counter -= 1
  		end
		@to_write.chop!.chop!
  		@chosen_constant = constant_prompt.to_i
	        @to_write << "\n"
  		@tab_counter.times { @to_write << "\t"}
                @to_write << "}\n\n"
  		@tab_counter -= 1
  	end
  	@to_write
  end

  File.open(file_name, 'a+') do |i|
  	puts("What country do you want to make a Module for?")
  	print(">")
  	@country_name = gets.strip.gsub(" ", "").capitalize
  	i << "module\s" + @country_name + "History\n"
  	i << control_flow
  	i << 'end'
  end
end

puts("What will we call this file?")
print('>')
input = gets.strip
create_history(input)

```

### Sad Project

`Need to create a 'story tree' to show the logic of the simulator's dialogue. Need to work harder on the test section. Need to add comments`

I hate watching the news. It depresses me so much. Everytime I watch the news I end up hearing a sad story that makes me want to cry. Just the other day I heard about how there are a lot of kids who get kicked out of there homes because their parents find out that they are either gay or pregnant. I was enraged by this. Instead of getting the care and nurturing these kids need, they get thrown out into what may easily become a death sentence. I think a `sad life simulator` might help people understand the problem...

```ruby
# sad_simulator.rb

player = {health: 5, luck: rand(0..3), sex: rand(0..1), std: false}

if(player[:sex] == 0)
  puts("You are a young boy. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet another boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("John's parents find the two of you doing something you should not be doing. They call your parents.")
  puts("Your parents scream \"We will not have a f?#&!t living in our house!\"")
  puts("They kick you out...")
  puts("...")
  gets.chomp

else
  puts("You are a young girl. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet a boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("You and John are now dating. You are in love.")
  puts("A month goes by and you notice something strange. Something that should be happening isn't happening.")
  puts("You go to the pharmacy to buy a pregnancy test. The lady at the counter gives you a wierd look.")
  puts("You take the test and it shows positive. You are pregnant...")
  puts("You are scared and confused. And need to talk to someone. You go talk to John. You can trust John.")
  puts('...')
  gets.chomp
  puts("John calls you a \"S#$%!\" and accuses you of sleeping with someone else.")
  puts("You go home in tears. Your parents are waiting for you.")
  puts("They found the pregnancy test. They scream \"We will not have a w$#*e living in our house!\"")
  puts("They kick you out...")
  puts('...')
end

while (player[:health] > 0) & (player[:health] < 10)
  puts("You're walking in the park. You are hungry and have no place to go.")
  puts("A creepy man walks up to  you and says he'll give you money if you come home with him.")
  puts("Do you say 'yes' or do you say 'no'?")
  print('>')
  answer = gets.chomp
  puts()

  if answer == 'no'
    player[:health] -= 1
    puts("You say \"no\" to the creepy man and run away. You are hungry, but you are not desperate...")
    puts("...")

  elsif ((rand(0..3) * player[:luck]) <= 6 ) & player[:std] == false
    puts("You say yes. You really don't have any other way to make money.")
    puts("You can't get a job because you have no employable skills or work experience.")
    puts("...")
    player[:std] = true

  else
    puts("You say yes. You really don't have any other way to make money.")
    puts("You can't get a job because you have no employable skills or work experience.")
    puts("...")

  end

  if player[:std] == true
    player[:health] -= 1
    puts("Something doesn't feel right...")
    puts('...')

  end
end

if (player[:health] <= 0) & (player[:std] == true)
  puts()
  puts("It turns out something was really wrong.")
  puts("At some point you contracted a sexually transmitted disease.")
  puts("You could have been saved if you went to a doctor and got treated.")
  puts("But you were just a kid. You couldn't afford to go to a doctor.")

elsif (player[:health] <= 0)
  puts()
  puts("You starved to death. You couldn't find a job to pay for such luxurious things as food.")

end 
```

Ok, that is pretty sad, but it isn't very comprehensive. The kid is almost guarenteed to die in this simulator, but the truth is that many kids who get kicked out of there homes end up surviving. Jake Shears of Scissor Sisters is an example of a gay kid who got kicked out of his home, but ended up living a successful life. I think it is fair to note that he is a lucky guy and is not a typical example of a kid who gets kicked out of his home. 

Luck has a strong influence on whether these kids live or die. It turns out that there are a number of shelters dedicated to pregnant teen girls and lgbtq youth who get kicked out of their homes. But, only few are lucky enough to either know that these shelters exist and be able to get to one. 

Also, not all parents will kick their children out for being gay or pregnant. Some parents not only accept these facts, but even whole-heartedly support their children. Again, luck determines whether a child is born into such an accepting and loving family.

I want my emulator to show that these kids still have a chance at living a decent life. But before I make that change I need to clean up my `sad_simulator.rb` file.

There is about 80 lines of code. That is a lot of code, but this code is not very functional. Most of the lines involve `puts()`. These `puts()` functions don't change and actually make it hard to find where the game logic is. I think it would be best to put these non-changing lines of code somewhere else, so we can focus on the actual coding logic. Let's refractor!

```ruby
# static_dialogue.rb

def boy_intro
  puts("You are a young boy. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet another boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("John's parents find the two of you doing something you should not be doing. They call your parents.")
  puts("Your parents scream \"We will not have a f?#&!t living in our house!\"")
  puts("They kick you out...")
  puts("...")
  gets.chomp
end

def girl_intro
  puts("You are a young girl. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet a boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("You and John are now dating. You are in love.")
  puts("A month goes by and you notice something strange. Something that should be happening isn't happening.")
  puts("You go to the pharmacy to buy a pregnancy test. The lady at the counter gives you a wierd look.")
  puts("You take the test and it shows positive. You are pregnant...")
  puts("You are scared and confused. And need to talk to someone. You go talk to John. You can trust John.")
  puts('...')
  gets.chomp
  puts("John calls you a \"S#$%!\" and accuses you of sleeping with someone else.")
  puts("You go home in tears. Your parents are waiting for you.")
  puts("They found the pregnancy test. They scream \"We will not have a w$#*e living in our house!\"")
  puts("They kick you out...")
  puts('...')
end

def creepy_man
  puts("You're walking in the park. You are hungry and have no place to go.")
  puts("A creepy man walks up to  you and says he'll give you money if you come home with him.")
  puts("Do you say 'yes' or do you say 'no'?")
  print('>')
end

def creepy_man_no
  puts("You say \"no\" to the creepy man and run away. You are hungry, but you are not desperate...")
  puts("...")
end

def creepy_man_yes
  puts("You say yes. You really don't have any other way to make money.")
  puts("You can't get a job because you have no employable skills or work experience.")
  puts("...")
end

def std_caught
  puts("Something doesn't feel right...")
  puts('...')
end

def std_death
  puts()
  puts("It turns out something was really wrong.")
  puts("At some point you contracted a sexually transmitted disease.")
  puts("You could have been saved if you went to a doctor and got treated.")
  puts("But you were just a kid. You couldn't afford to go to a doctor.")
end

def starve_death
  puts()
  puts("You starved to death. You couldn't find a job to pay for such luxurious things as food.")
end
```

```ruby
#sad_simulator.rb

require_relative 'static_dialogue'

player = {health: 5, luck: rand(0..3), sex: rand(0..1), std: false}

if(player[:sex] == 0)
  boy_intro

else
  girl_intro

end

while (player[:health] > 0) & (player[:health] < 10)
  creepy_man
  answer = gets.chomp
  puts()

  if answer == 'no'
    player[:health] -= 1
    creepy_man_no

  elsif ((rand(0..3) * player[:luck]) <= 6 ) & player[:std] == false
    player[:std] = true
    creepy_man_yes
    std_caught
   
  else
    creepy_man_yes

  end

  if player[:std] == true
    player[:health] -= 1

  end
end

if (player[:health] <= 0) & (player[:std] == true)
  std_death

elsif (player[:health] <= 0)
  starve_death
end 
      
```

```ruby
#sad_simulator.rb

require_relative 'static_dialogue'

@player = {health: 5, luck: rand(0..3), sex: rand(0..1), std: false}

gender = @player[:sex] == 0 ? 'boy' : 'girl'

@story = Hash.new(["print", 0])

#functions get called inside the 
def family_situation(luck, gender)
  situation = luck * rand(0..3)
  
  if situation >= 6 
    @story[:family] = ['good_family_' + gender, 10] 
  else
    @story[:family] = ['bad_family_'+ gender, 0]
  end
end

def john_situation(luck, gender)
  situation = luck * rand(0..3)
  
  if situation >= 6
    @story[:john_ko] = ['good_john_'+ gender + "_kicked_out", 10]
    
    if gender == 'girl'
      @story[:john] = ['good_john_girl', 0]
    end
  else 
    if gender == 'boy'
      @story[:john_ko] = ['bad_john_boy_kicked_out', 0]
    else
      @story[:john] = ['bad_john_girl', 0]
    end
  end
end

def creepy_loop
  creepy_man
  answer = gets.chomp
  puts()

  if answer == 'no'
    @player[:health] -= 1
    creepy_man_no

  elsif ((rand(0..3) * @player[:luck]) < 6 ) & @player[:std] == false
    @player[:std] = true
    creepy_man_yes
    std_caught
   
  else
    creepy_man_yes

  end

  if @player[:std] == true
    @player[:health] -= 1
  end
end

def homeless_situation(luck, sex)
  situation = luck * rand(0..4)
  p situation
  if situation >= 6
    @story[:homeless] = ['shelter_' + sex, 10]
  else
    @story[:homeless] = ['creepy_loop', 0] 
  end
end


john_situation(@player[:luck], gender)
family_situation(@player[:luck], gender)

if(gender == 'boy')
  boy_intro

else
    girl_intro
end


send(@story[:john][0]) 
@player[:health] += @story[:john][1]

send(@story[:family][0])
@player[:health] += @story[:family][1]

if @player[:health] >= 10
  credits
  exit
end


send(@story[:john_ko][0])
@player[:health] += @story[:john_ko][1]

if @player[:health] >= 10
  credits
  exit
end


while (@player[:health] > 0) & (@player[:health] < 10)
  p(@player)
  p(@story)
  @story[:homeless] = homeless_situation(@player[:luck], gender)
  send(@story[:homeless][0])
  @player[:health] += @story[:homeless][1]
end

if (@player[:health] <= 0) & (@player[:std] == true)
  std_death

elsif (@player[:health] <= 0)
  starve_death
end 

if (@player[:health] >= 10) & (@player[:std] == true)
  shelter_std
end
      
credits
```

```ruby
# static_dialogue.rb

def boy_intro
  puts("You are a young boy. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet another boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("John's parents find the two of you doing something you should not be doing. They call your parents.")
  puts("...")
  gets.chomp
end

def bad_family_boy
  puts("Your parents scream \"We will not have a f?#&!t living in our house!\"")
  puts("They kick you out...")
  puts("...")
  gets.chomp
end

def good_family_boy
  puts("Your parents. Wait for you quietly at home. They are noticebly uncomfortable.")
  puts('...')
  gets.chomp
  puts("Your dad, tries to leave the room, but your mom tells him to \" Be aman and talk to your son\"!")
  puts("She leaves the two of you alone.")
  puts('...')
  gets.chomp
  puts("Your dad mumbles a lot. He really feels uncomfortable.")
  puts("mumble \"...just because he and you can't get pregnant doesn't mean... \" mumble mumble ")
  puts("mumble mumble \"...use condoms...\"  mumble mumble ")
  puts("He clears his throat")
  puts('...')
  gets.chomp
  puts("\"Son, I love you. I hope you know that. Please be careful, ok?\"")
  puts("...")
  gets.chomp
end


def good_john_boy_kicked_out
  puts("You tell John that you were kicked out of your house.")
  puts("John invites you to stay at his place.")
  puts("You ask him about his parents.")
  puts("Parents are sorry that it got so bad. They didn't think your parents would be so cruel.")
  puts('...')
  gets.chomp
end



def bad_john_boy_kicked_out
  puts("You try to talk to John, but his parents sent him away to a gay-rehab institute")
  puts("You have no one else to turn to.")
  puts("...")
  gets.chomp
end

def girl_intro
  puts("You are a young girl. Your family just moved to a new town and you don't know anyone.")
  puts("At your new school, you meet a boy named John. John is nice to you. You like John.")
  puts("One day he invites you to his house. It turns out he likes you too. He REALLY likes you.")
  puts("...")
  gets.chomp
  puts("You and John are now dating. You are in love.")
  puts("A month goes by and you notice something strange. Something that should be happening isn't happening.")
  puts("You go to the pharmacy to buy a pregnancy test. The lady at the counter gives you a wierd look.")
  puts("You take the test and it shows positive. You are pregnant...")
  puts("You are scared and confused. And need to talk to someone. You go talk to John. You can trust John.")
  puts('...')  
  gets.chomp
end

def bad_family_girl
  puts("You go home in tears. Your parents are waiting for you.")
  puts("They found the pregnancy test. They scream \"We will not have a w$#*e living in our house!\"")
  puts("They kick you out...")
  puts('...')
  gets.chomp
end

def good_family_girl
  puts("You go home in tears. Your parents are waiting for you. They are noticebly uncomfortable")
  puts("They found the pregnancy test. Your dad gets up and says \"I'll let you two girls talk about this alone\"")
  puts("Your mom clears here throat")
  gets.chomp
  puts("\"This is a big shock to both me and your father. You are way too young to be a mother.\"")
  gets.chomp
  puts("\"But I guess what is done is done. We don't have a lot of money, but we should be able to feed another mouth\"")
  puts("\"Your father and I both agreed that the best thing for you is to stay in school.\"")
  puts("\"At some point you will need to start working, but for now your priority should be to graduate\"")
  puts("She clears her throat again.")
  gets.chomp
  puts("\"Your life is going to be a lot harder from here on out.\"")
  puts("\"but it is important that you know that we love you and will support you as much as we can.\"")
  puts("\"I love you\"")
  puts('...')
  gets.chomp
end

def good_john_girl
  puts("John is obviously shocked. He asks \"Are you sure your pregnant?\"")
  puts("You confirm that it's true")
  puts("...")
  gets.chomp
end

def good_john_girl_kicked_out
  puts("You can stay at my place. My parents won't mind.")
  puts('...')
  gets.chomp
end

def bad_john_girl
  puts("John calls you a \"S#$%!\" and accuses you of sleeping with someone else.")
  puts('...')
  gets.chomp
end

def shelter_boy
  puts("You are walking in town.")
  puts("You pass an electronics store with tvs in the window")
  puts("The news is on.")
  puts('...')
  gets.chomp
  puts("The news is talking about homeless shelters for lgbtq teens.")
  puts("There is even one in this town!")
  puts("You go there immediately.")
  puts('...')
  gets.chomp
  puts("The shelter accepts you with open arms!")
  puts("They begin scheduling doctor appointments to check on the health of you and your baby")
  puts('They let you know about everything they can offer you')
  puts('...')
  gets.chomp
end

def shelter_girl
  puts("You are walking in town.")
  puts("You pass an electronics store with tvs in the window")
  puts("The news is on.")
  puts('...')
  gets.chomp
  puts("The news is talking about homeless shelters for pregnant teens.")
  puts("There is even one in this town!")
  puts("You go there immediately.")
  puts('...')
  gets.chomp
  puts("The shelter accepts you with open arms!")
  puts("They begin scheduling doctor appointments to check on the health of you and your baby")
  puts('They let you know about everything they can offer you')
  puts('...')
  gets.chomp
end

def shelter_std
  puts("After being sent to the doctor's office you are told that you were infected by an STD")
  puts("The doctor tells you that you are lucky they were able to catch it early")
  puts("You will be able to live a healthy life if you just follow his instructions.")
  puts('...')
  gets.chomp
end

def creepy_man
  puts("You're walking in the park. You are hungry and have no place to go.")
  puts("A creepy man walks up to  you and says he'll give you money if you come home with him.")
  puts("Do you say 'yes' or do you say 'no'?")
  print('>')
end

def creepy_man_no
  puts("You say \"no\" to the creepy man and run away. You are hungry, but you are not desperate...")
  puts("...")
  gets.chomp
end

def creepy_man_yes
  puts("You say yes. You really don't have any other way to make money.")
  puts("You can't get a job because you have no employable skills or work experience.")
  puts("...")
  gets.chomp
end

def std_caught
  puts("Something doesn't feel right...")
  puts('...')
  gets.chomp
end

def std_death
  puts()
  puts("It turns out something was really wrong.")
  puts("At some point you contracted a sexually transmitted disease.")
  puts("You could have been saved if you went to a doctor and got treated.")
  puts("But you were just a kid. You couldn't afford to go to a doctor.")
  puts('...')
  gets.chomp
end

def starve_death
  puts()
  puts("You starved to death. You couldn't find a job to pay for such luxurious things as food.")
  puts('...')
  gets.chomp
end

def credits
  puts('Lifecall is an organization dedicated to pregnant women in need.')
  puts('To learn more, check out their website: http://www.lifecall.org/shelters.html')
  puts('...')
  gets.chomp
  puts('The Ali Forney center is dedicated to helping homeless lgbtq youth in the United States')
  puts('To learn more, check out their website: http://www.aliforneycenter.org/')
  puts('...')
  gets.chomp
end
```

Wow... this simulator is hard. You're lucky if you come out of the game alive. In fact, the game is rigged against the player. The living in this simulator is not impossible, but it is really unlikely. Trust me, I played the game at least a hundred times to prove that each situation can be displayed without any bugs. That was a really tedious process. I wish there was a better way to check to see if this simulator was bug-free...

OH RIGHT!!!!

Sorry, I totally forgot. There is definitely an easier way. Ruby has a couple of tools to automatically test your code. Let's see if we can make a test for this slightly happier simulator. But, ofcourse, we have to clean our code up a little first. In order to test all our functional functions (not the static ones...) we need to put them in a seperate file from what we plan on running. let's put our cunctions somewhere nice:

```ruby
# sad_functions.rb

def family_situation(luck, gender)
  situation = luck * rand(0..3)
  
  if situation >= 6 
    @story[:family] = ['good_family_' + gender, 10] 
  else
    @story[:family] = ['bad_family_'+ gender, 0]
  end
end

def john_situation(luck, gender)
  situation = luck * rand(0..3)
  
  if situation >= 6
    @story[:john_ko] = ['good_john_'+ gender + "_kicked_out", 10]
    
    if gender == 'girl'
      @story[:john] = ['good_john_girl', 0]
    end
  else 
    if gender == 'boy'
      @story[:john_ko] = ['bad_john_boy_kicked_out', 0]
    else
      @story[:john] = ['bad_john_girl', 0]
    end
  end
end

def creepy_response(answer)
  
  if answer == 'no'
    @player[:health] -= 1
    @story[:creep] = ["creepy_man_no"]

  elsif ((rand(0..3) * @player[:luck]) < 6 ) & @player[:std] == false
    @player[:std] = true
    @story[:creep] = ["creepy_man_yes", "std_caught"]
   
  else
    @story[:creep] = ["creepy_man_yes"]
  end

  if @player[:std] == true
    @player[:health] -= 1
  end
end

def creepy_loop
  creepy_man
  answer = gets.chomp
  puts()

  creepy_response(answer)
  @story[:creep].each { |i| send(i)}

end

def homeless_situation(luck, sex)
  situation = luck * rand(0..4)

  if situation >= 6
    @story[:homeless] = ['shelter_' + sex, 10]
  else
    @story[:homeless] = ['creepy_loop', 0] 
  end
end


def story_time

  if(@gender == 'boy')
    boy_intro
  else
      girl_intro
  end
  
  send(@story[:john][0]) 
  @player[:health] += @story[:john][1]

  send(@story[:family][0])
  @player[:health] += @story[:family][1]

  if @player[:health] >= 10
    credits
    exit
  end


  send(@story[:john_ko][0])
  @player[:health] += @story[:john_ko][1]

  if @player[:health] >= 10
    credits
    exit
  end


  while (@player[:health] > 0) & (@player[:health] < 10)
    p(@player)
    p(@story)
    @story[:homeless] = homeless_situation(@player[:luck], @gender)
    send(@story[:homeless][0])
    @player[:health] += @story[:homeless][1]
  end

  if (@player[:health] <= 0) & (@player[:std] == true)
    std_death

  elsif (@player[:health] <= 0)
    starve_death
  end 

  if (@player[:health] >= 10) & (@player[:std] == true)
    shelter_std
  end
        
  credits
end

```

```ruby
#sad simulator

require_relative 'static_dialogue'
require_relative 'sad_functions'

@player = {health: 5, luck: rand(0..3), sex: rand(0..1), std: false}

@gender = @player[:sex] == 0 ? 'boy' : 'girl'

@story = Hash.new(["print", 0])

john_situation(@player[:luck], @gender)
family_situation(@player[:luck], @gender)

story_time
```

```ruby
# sad_test.rb

require_relative "sad_functions"
require_relative "static_dialogue"

require "test/unit"

class SadSimulationTest < Test::Unit::TestCase
	
	def setup
		@story = {}
	end

	def test_lucky_boy_immediate_win
		family_situation(10, 'boy')
		assert_equal(['good_family_boy', 10], @story[:family])
	end

	def test_lucky_girl_immediate_win
		family_situation(10, 'girl')
		assert_equal(['good_family_girl', 10], @story[:family])
	end

	def test_unlucky_boy_immediate_lose
		family_situation(0, 'boy')
		assert_equal(['bad_family_boy', 0], @story[:family])
	end

	def test_unlucky_girl_immediate_lose
		family_situation(0, 'girl')
		assert_equal(['bad_family_girl', 0], @story[:family])
		
		john_situation(0, 'girl')
		assert_equal(['bad_john_girl', 0], @story[:john])

		homeless_situation(0, 'girl')
		assert_equal(['creepy_loop', 0], @story[:homeless])

		@player = {health: 5, std: false, luck: 0}
		
		creepy_response('no')
		assert_equal(4, @player[:health])

		creepy_response('yes')
		assert_equal(["creepy_man_yes", "std_caught"], @story[:creep])
		assert_equal(3, @player[:health])
		assert_equal(true, @player[:std])

		creepy_response('no')
		assert_equal(1, @player[:health])
	end

	def test_unlucky_boy_immediate_lose
		family_situation(0, 'boy')
		assert_equal(['bad_family_boy', 0], @story[:family])
		
		john_situation(0, 'boy')
		assert_equal(['bad_john_boy_kicked_out', 0], @story[:john_ko])

		homeless_situation(0, 'boy')
		assert_equal(['creepy_loop', 0], @story[:homeless])

		@player = {health: 5, std: false, luck: 0}
		
		creepy_response('no')
		assert_equal(4, @player[:health])

		creepy_response('yes')
		assert_equal(["creepy_man_yes", "std_caught"], @story[:creep])
		assert_equal(3, @player[:health])
		assert_equal(true, @player[:std])

		creepy_response('no')
		assert_equal(1, @player[:health])
	end
end
```

### Frozen Office Project

`Add another song? Add phrase sentiment? Refractor so song is in one file, sentience module is in other file, and basic code is in another file.`

You know what? We've done some pretty challenging things. We've learned about testing, about refractoring, writing functions that write functions, and creating files. That is pretty impressive. Let's take a break and reflect on one of my favorite Disney songs. 

```ruby
# frozen.rb 

favorite_song = "
The snow glows white on the mountain tonight
Not a footprint to be seen.
A kingdom of isolation,
and it looks like I'm the Queen
The wind is howling like this swirling storm inside
Couldn't keep it in;
Heaven knows I've tried

Don't let them in,
don't let them see
Be the good girl you always have to be
Conceal, don't feel,
don't let them know
Well now they know

Let it go, let it go
Can't hold it back anymore
Let it go, let it go!
Turn away and slam the door.
I don't care what they're going to say.
Let the storm rage on.
The cold never bothered me anyway.1

It's funny how some distance,
makes everything seem small.
And the fears that once controlled me, can't get to me at all
It's time to see what I can do,
to test the limits and break through.
No right, no wrong, no rules for me.
I'm free!

Let it go, let it go.
I am one with the wind and sky.
Let it go, let it go.
You'll never see me cry.
Here I'll stand, and here I'll stay.
Let the storm rage on.

My power flurries through the air into the ground.
My soul is spiraling in frozen fractals all around
And one thought crystallizes like an icy blast
I'm never going back; the past is in the past!

Let it go, let it go.
And I'll rise like the break of dawn.
Let it go, let it go
That perfect girl is gone
Here I stand, in the light of day.

Let the storm rage on!
The cold never bothered me anyway...
"
```
What a beautiful song. I sing it all the time. Well...sort of. I actually have a pretty bad memory. The only lyrics I actually sing are `let it go`. I really wish there was a way I can work on memorizing the lyrics. Maybe, if I spend time memorizing the lyrics that show up the most, then I will have an easer time memorizing the entire song. Well, we're almost done this tutorial, which means we should be able to do almost anything. Let's try to make a function that:

````
A: Counts how many times each lyric shows up. 
B: Orders the each lyric by most occuring to least occuring
```

Let's take a second to figure out how we should do this. We have a variable with one large string. The `String` class has the method `split()`. `split()` accepts a string which we use to locate where we want to "split" the original string. Where should we split the string in order to isolate each word in the song? Typically, in most written language, there is a space between every word. We can seperate the `frozen` string by using `split(' ')`. 

Ok, so we figured out how to isolate each individual word into one large array. Now, how do we count how many times a particular word shows up. We should iterate through this array and use a counter to record whenever a word shows up. We want to see how many times a lyric shows up. We want to write specific information for different things in a group. In general, when you want to create information for many different things you should use a hash with a key representing each individual thing, and the value storing the information for each individual thing. Ok, so we know we should use a hash to store the information, but how do we create the information? Let's use Ruby's recursive `+=` method when ever a key shows up in the array. 

finally we can sort a hash using the `sort_by` method which can be used to sort a hash from smallest to largest value. This sorting method can be used by typing `.sort_by{|k,v| v}`. Since this orders from least value to largest value, we will need to use the `.reverse` method to switch the order. 

```
A: Counts how many times each lyric shows up. 
  a: split the song up using the split() method
  b: create a hash with the lyric as the key and how many times the lyric occurs as the value
  c: add to they value whenever we see an instance of the lyric using += 1. Default value for non-existing keys should be 0.
B: Orders the each lyric by most occuring to least occuring
  a: sort the hash by using sorty_by()  and reverse() methods.
```

This is my first attempt at making the function.

```ruby
# frozen.rb 

favorite_song = "
The snow glows white on the mountain tonight
Not a footprint to be seen.
A kingdom of isolation,
and it looks like I'm the Queen
The wind is howling like this swirling storm inside
Couldn't keep it in;
Heaven knows I've tried

Don't let them in,
don't let them see
Be the good girl you always have to be
Conceal, don't feel,
don't let them know
Well now they know

Let it go, let it go
Can't hold it back anymore
Let it go, let it go!
Turn away and slam the door.
I don't care what they're going to say.
Let the storm rage on.
The cold never bothered me anyway.1

It's funny how some distance,
makes everything seem small.
And the fears that once controlled me, can't get to me at all
It's time to see what I can do,
to test the limits and break through.
No right, no wrong, no rules for me.
I'm free!

Let it go, let it go.
I am one with the wind and sky.
Let it go, let it go.
You'll never see me cry.
Here I'll stand, and here I'll stay.
Let the storm rage on.

My power flurries through the air into the ground.
My soul is spiraling in frozen fractals all around
And one thought crystallizes like an icy blast
I'm never going back; the past is in the past!

Let it go, let it go.
And I'll rise like the break of dawn.
Let it go, let it go
That perfect girl is gone
Here I stand, in the light of day.

Let the storm rage on!
The cold never bothered me anyway...
"

def lyrics_counter(song)
	words = song.split(' ')
	lyrics = Hash.new(0)
	words.each {|i| lyrics[i] += 1}
	#y = x.downcase.split('')



	#letters.map do |k,v| 
	#	vowels.include?(k) ? letters[k]=[v, true] : letters[k] = [v, false]	
	#end

	lyrics = lyrics.sort_by {|k,v| -v}.to_h
	lyrics
end

lyrics_counter(favorite_song)
```

This function is far from perfect. 'The' and 'the' are counted as different words. Also, 'go', 'go!', and 'go,' are counted as different words. We can rememdy this by downcasing the string before it goes through the rest of the function. We will use the `gsub` method, which replaces one character in a string with a different character. The first argument in the `gsub` method is the character you want to replace and the second argument is the character that will replace the first argument. 

```ruby
# frozen.rb 

favorite_song = "
The snow glows white on the mountain tonight
Not a footprint to be seen.
A kingdom of isolation,
and it looks like I'm the Queen
The wind is howling like this swirling storm inside
Couldn't keep it in;
Heaven knows I've tried

Don't let them in,
don't let them see
Be the good girl you always have to be
Conceal, don't feel,
don't let them know
Well now they know

Let it go, let it go
Can't hold it back anymore
Let it go, let it go!
Turn away and slam the door.
I don't care what they're going to say.
Let the storm rage on.
The cold never bothered me anyway.1

It's funny how some distance,
makes everything seem small.
And the fears that once controlled me, can't get to me at all
It's time to see what I can do,
to test the limits and break through.
No right, no wrong, no rules for me.
I'm free!

Let it go, let it go.
I am one with the wind and sky.
Let it go, let it go.
You'll never see me cry.
Here I'll stand, and here I'll stay.
Let the storm rage on.

My power flurries through the air into the ground.
My soul is spiraling in frozen fractals all around
And one thought crystallizes like an icy blast
I'm never going back; the past is in the past!

Let it go, let it go.
And I'll rise like the break of dawn.
Let it go, let it go
That perfect girl is gone
Here I stand, in the light of day.

Let the storm rage on!
The cold never bothered me anyway...
"

def lyrics_counter(song)
	special_characters = [';', ':', '.', '!', ',']
	words = song.downcase
	
	special_characters.each {|i| words.gsub!(i, '')}
	
	words = words.split(' ')

	lyrics = Hash.new(0)
	words.each {|i| lyrics[i] += 1}

	lyrics = lyrics.sort_by {|k,v| v}.reverse.to_h
	lyrics
end

puts(lyrics_counter(favorite_song))
```
Ok, cool. We now have a hash of lyrics for the best song of all time. Did you know that this song is an inspiration to every boy, girl, and programmer in the world? It is true. I once heard that inspirational songs normally mix sad themes and happy themes. In the movie, this song starts right after Queen Elsa ran away from her kingdom. She had been taught her entire life that she was a freak and should be hidden from society. She was told her powers are a danger to her and everyone around her, so she hid in her room her entire adolescence. She ran away once people found out who she really was. This song is her realization that she doesn't have to hide who she is anymore. She is finally free to be herself. The words she uses reflect both her saddness and her happiness. Let's make our function reflect this.

We can show the happiness/sadness of this song by creating a sentiment hash. Everyword has a score: -1, 0, or 1. Words that have a happy sentiment should have a score of +1. Words that have a sad sentiment should have a score of -1. Neutral words should have a sentiment of 0. Let's make a sentiment hash and use it to measure the sentiment of the song that needs to be sung more often. 

```ruby
# frozen.rb

favorite_song = "
The snow glows white on the mountain tonight
Not a footprint to be seen.
A kingdom of isolation,
and it looks like I'm the Queen
The wind is howling like this swirling storm inside
Couldn't keep it in;
Heaven knows I've tried

Don't let them in,
don't let them see
Be the good girl you always have to be
Conceal, don't feel,
don't let them know
Well now they know

Let it go, let it go
Can't hold it back anymore
Let it go, let it go!
Turn away and slam the door.
I don't care what they're going to say.
Let the storm rage on.
The cold never bothered me anyway.1

It's funny how some distance,
makes everything seem small.
And the fears that once controlled me, can't get to me at all
It's time to see what I can do,
to test the limits and break through.
No right, no wrong, no rules for me.
I'm free!

Let it go, let it go.
I am one with the wind and sky.
Let it go, let it go.
You'll never see me cry.
Here I'll stand, and here I'll stay.
Let the storm rage on.

My power flurries through the air into the ground.
My soul is spiraling in frozen fractals all around
And one thought crystallizes like an icy blast
I'm never going back; the past is in the past!

Let it go, let it go.
And I'll rise like the break of dawn.
Let it go, let it go
That perfect girl is gone
Here I stand, in the light of day.

Let the storm rage on!
The cold never bothered me anyway...
"
# Let's set the default value of the sentiment hash to 0. We only need to explicitly
# list + or - values.
# Lets make sentiments a @global_variable because we may want to use it within a function
@sentiments = Hash.new(0)

# scores were scientifically determined by my personal mood when reading each word.
populate_sentiment = {
	dont: -1,
	like: 1,
	never: -1, 
	storm: -1, 
	rage: -1,
	no: -1,
	stand: 1,
	back: -1,
	cant: -1,
	know: 1,
	going: 1,
	cold: -1,
	wind: -1,
	bothered: -1,
	:break => -1,
	knows: 1,
	limits: -1,
	controlled: 1,
	right: 1,
	fears: -1,
	small: -1,
	distance: -1, 
	funny: 1,
	wront: -1,
	rules: -1, 
	free: 1,
	sky: 1,
	care: 1,
	cry: -1,
	door: -1,
	slam: -1,
	away: -1,
	power: 1, 
	flurries: 1,
	well: 1,
	air: 1, 
	feel: 1, 
	conceal: -1,
	good: 1,
	ground: 1, 
	soul: 1, 
	sprialling: -1, 
	frozen: -1, 
	heaven: 1,
	swirling: 1, 
	howling: -1,
	crystallizes: 1, 
	icy: -1, 
	isolation: -1, 
	dawn: 1, 
	kingdom: 1, 
	perfect: 1, 
	light: 1, 
	day: 1, 
	snow: 1
}

# you can combine two hashes by using the merge method
@sentiments.merge!(populate_sentiment)

def lyrics_counter(song)
	special_characters = [';', ':', '.', '!', ',', "'"]
	words = song.downcase
	
	special_characters.each {|i| words.gsub!(i, '')}
	
	words = words.split(' ')

	lyrics = Hash.new(0)
	words.each {|i| lyrics[i] += 1}

	lyrics = lyrics.sort_by {|k,v| v}.reverse.to_h
	lyrics
end

# add_sentiment turns the value of lyrics_counter() hashes into arrays
# the value[0] is frequency of word. value[1] is word score.
def add_sentiment(hash_of_words)
	with_sentiment = {}
	hash_of_words.each {|k,v| with_sentiment[k] = [v, v * @sentiments[k.intern]]}
	with_sentiment
end

# song_sentiment adds all the word scores together 
def song_sentiment(hash_of_sentiment)
	score = 0
	hash_of_sentiment.each {|k,v| score += v[1]}
	score
end

x = lyrics_counter(favorite_song)
y = add_sentiment(x)
p song_sentiment y
```

This function has given the most beautiful song in the world a sentiment score of -11. I don't know if that is high or low, but I do know that this song has made me cry at least 10 different times. If we really wanted to know the significance of each sentiment score we would have to run these functions on hundreds of different songs and work a little more on the @sentiments hash. 

I have a very emotional friend in another country. He spends a lot of time with his emotions and has the natural talent of identifying whether a word is normally a happy word or a sad word. He would be a great help in developing our @sentiments hash. The only problem is he really doesn't know anything about Ruby. And hates it whenever I try to explain a Ruby concept to him. However, he has LibreOffice (the open source version of M#!*@soft Office). I don't use any office software, because I have a natural fear of spreadsheets, powerpoints, and word processors (sublime is cool though. sublime isn't like the rest of those scary processors). Because I don't have office software, I can't send him a normal looking spreadsheet. 

However, I do know that all spreadsheet software can read Coma Seperated Value files. CSVs are essentially the samething as spreadsheets, but where each data point in a spreadsheet is located within a box (a cell), each data point within a CSV file is located between commas, or semicolons, or colons, or tabs...or really anything you want. Commas are just one  of the more commonly known seperators in these types of files. 

Let's make a few functions that can create CSV files from our hashes. In order to do this we will need to:

```
A: Determine whehther we want our keys to represent Column names or Row names.
B: Convert our hashes into a string with a seperator separating each data point.
C: We should be able to read the CSV file we created. 
D: We should also be able to recreate the hashes from the CSV file. 
```



```ruby
def write_csv_by_column(file_name, hash, seperator, rewrite = false)
	modifier = rewrite == false ? 'a+' : 'w' 
	to_write = ['']
	num_values = hash.max_by { |k,v| v}[1].length
	num_values.times { to_write << ''}
	hash.each do |k,v|
		to_write[0] += "#{k}#{seperator}"
		(0...v.length).each {|i| to_write[i+1] += "#{v[i]}#{seperator}"  }		
		if num_values != v.length
			((v.length + 1 )...(num_values + 1)).each {|i| to_write[i] += "NA#{seperator}"}
		end
	end 
	to_write.each {|i| seperator.length.times {i.chop!}}	
	File.open(file_name, modifier) { |i| to_write.each { |j| i << j + "\n" }}
end

def write_csv_by_row(file_name, hash, seperator, rewrite = false)
	modifier = rewrite == false ? 'a+' : 'w' 
	num_values = hash.max_by { |k,v| v}[1].length
	to_write = ""
	hash.each do |k,v|
		to_write << "#{k}#{seperator}"
		v.each {|i| to_write << "#{i}#{seperator}"}
		if v.length != num_values
			(num_values-v.length).times { to_write << "NA#{seperator}"}
		end
		seperator.length.times {to_write.chop!}
		to_write << "\n"
	end
	File.open(file_name, modifier) { |i| i << to_write }

end

def read_csv(file_name, seperator)
	to_read = ""
	File.readlines(file_name).each { |i| to_read << i.gsub(seperator, "|") }
	to_read
end

def csv_to_hash_by_column(csv)
	rows = csv.split("\n").map! { |i| i.split("|")}
	hash = {}
	(0...rows[0].length).each do |i|
		key = rows[0][i]
		value = []
		(1...rows.length).each {|j| value << rows[j][i] }
		hash[key] = value
	end
	hash
end

def csv_to_hash_by_row(csv)
	rows = csv.split("\n").map! {|i| i.split("|")}
	hash = {}
	rows.each do |i|
		key = i[0]
		value = []
		(1...i.length).each {|j| value << i[j]}
		hash[key] = value
	end
	hash
end
```
