Like the other languages, Ruby also support the Object Oriented jargons.

### Classes in Ruby

Classes can be created using the class keyword.

You can check the type of class of an object by calling the class method on that object.

```ruby
puts 1.class
puts "".class
puts [].class
```

Result of the program execution is below.
```ruby
Fixnum
String
Array
```

We can also check if the object of certain type.
```ruby
puts 1.is_a?(Integer)
puts 1.is_a?(String)
```

Result of the program execution is below.
```ruby
true
false
```

So, in ruby all the classes are simply object that belongs to the class Class.

```ruby
1.class.class
```

Result of the program execution is below.
```ruby
Class
```


### Create an object of a class

You can create an instance of that class by calling the new keyword.

```ruby
Object.new
```

### Create a Class

You can Crete a class in Ruby like below.

```ruby
class Rectangle
  def initialize(length, breadth)
    @length = length
    @breadth = breadth
  end

  def perimeter
    2 * (@length + @breadth)
  end
end
```

to instantiate this you need to invoke as below.

```ruby

# Create an object of the Rectangle class
rectangle = Rectangle.new(5, 10)

# Call the perimeter method
perimeter = rectangle.perimeter

# Output the result
puts "Perimeter: #{perimeter}"

```

The keyword def is what we use to create a method called perimeter. You will observe that Ruby follows a two-space indentation convention and sections of code are typically closed using the keyword end.

