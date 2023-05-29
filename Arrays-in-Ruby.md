### Empty Arrays

Arrays can be crated in two ways.(Empty Array)

```ruby
[]
Array.new
```

### Building Arrays

You can create an arrays with set of values like below.

```ruby
[1,2,3,4,5]
```

> Arrays in Ruby allow you to insert any kind of object in the single array. Means there is no concept of type.

So, below code is perfectly acceptable.

```ruby
[1, "one", 2, "Tiger"]
```

### Look up data in Arrays

Array in Ruby starts with index 0 like other programming languages.So, you can easily loop up for any value using the index as below.

```ruby
[1, 2, 3, 4, 5][2]
```

> To get the 5th element(value) in the given array 
```ruby
[1, 2, 3, 4, 5, 6, 7][4]
```

Index can also start from the end. This is achieved by using the negative numbers.
This is called reverse index lookup.

In this case the value of index starts with -1 and goes on to the left decreasing as below.

In this code snippet we are looking up the value at 5th position from the right.

```ruby
3.0.0 :001 >
3.0.0 :002 > [1, 2, 3, 4, 5][-5]
 => 1
3.0.0 :003 >
```

Let's take another example to get the last value in the given array.

```ruby
[1, 2, 3, 4, 5]
```

### Growing Arrays

In Ruby, arrays are not of fixed size like in some other programming languages. They can dynamically expand or shrink as needed. Additionally, arrays in Ruby can store objects of any type, including numbers and other data types.

To append the string "Hello" to an array, you can use the << (append) operator. Here's an example:

```ruby
array = [1, 2, 3, 4, 5]
array << "Hello"
```

After executing this code, the array will contain the elements [1, 2, 3, 4, 5, "Hello"].

Alternatively, you can use the push method to add an element to an array. Here's an example:

```ruby
array = [1, 2, 3, 4, 5]
array.push("Hello")
```

After executing this code, the array will also contain the elements [1, 2, 3, 4, 5, "Hello"].

Both the << operator and the push method achieve the same result of adding an element to the end of the array.

