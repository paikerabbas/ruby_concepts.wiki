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