### Return in Ruby

As the other programming language you need to write the return keyword to return result from the method. In ruby you don't need to specify the return keyword.

Any expression which is written in the last line inside the method, will be returned.

Lets see in the below example.

```ruby
def sum_of_two_numbers num1, num2
  sum = num1 + num2
end
```

So in this example, we are not using the return keyword. But this method will return the sum of both the numbers.

```ruby
sum_of_two_numbers(2, 3)
```

And you will get the result as 5

[Reference](http://ruby-for-beginners.rubymonstas.org/writing_methods/return_values.html)




### Arguments in Ruby

required -> optional -> variable -> keyword

### Required Argument

required arguments is what you get by default.

```ruby
def write(file, data, mode)
end

write("cats.txt", "cats are cool!", "w")
```

if you done pass the exact argument, you will get the below error

```ruby
write("shopping_list.txt", "bacon")

ArgumentError: wrong number of arguments (2 for 3)
```

### Optional Arguments

There are some optional arguments, for which you can skip it in the method call. Because its default value is given already like below.

```ruby
def write(file, data, mode = "w")
end
```

You can call this method in below ways

```ruby
write("my file.txt", "my data")
write("my file.txt", "my data", X)
```

### Keyword Arguments (Named Arguments)

Till now you saw that you need to pass the arguments in the way they are defined in the method definition.
But with the keyword arguments you can pass arguments in any sequence because they are passed like key:value pair like below.

```ruby
def write(file:, data:, mode: "ascii")
end
```

you can call above method like this.

```ruby
write(data: 123, file: "test.txt")
```

### Variable Arguments

If you want to take an unlimited amount of values, use variable arguments like below.

```ruby
def print_all(*args)
end

print_all(1, 2, 3, 4, 5)
```

A variable argument is an array with all the values based to it.

[Reference](https://www.rubyguides.com/2018/06/rubys-method-arguments/)
