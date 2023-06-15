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


