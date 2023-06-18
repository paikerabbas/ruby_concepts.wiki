### Creating a Hash

Hash is a collection of key value pairs.

A blank hash can be declared by curly brances {}.

```ruby
student_ages = {
    "Jack" => 10,
    "Jill" => 12,
    "Bob" => 14
  }
```

### Get a value from Hash

You can get the value from the hash using [] operator. The key of the required value should be inside this [] operator.
Below an example to get the value of Bob

```ruby
student_ages["Bob"]
```

### Updating a Hash

Once you have created a Hash object. You can add a new key:value pair or update the value of an existing hash key.

```ruby
restaurant_menu = {}
restaurant_menu["Dal Makhani"]=4.5
restaurant_menu["Tea"]=2
```

### Iterate a Hash

You can use the each method to iterate Hash. But this passes two values to the block.

```ruby
restaurant_menu = { "Ramen" => 3, "Dal Makhani" => 4, "Coffee" => 2 }
restaurant_menu.each do | item, price |
  puts "#{item}: $#{price}"
end
```


```ruby
restaurant_menu = { "Ramen" => 3, "Dal Makhani" => 4, "Coffee" => 2 }
# write the each loop here. 
restaurant_menu.each do |item, price|
  restaurant_menu[item] = price + price*0.1
end
```

### Get the keys and values from the Hash

Every Hash object has two methods: keys and values. 
keys --> Gives all the keys in an array
values --> Gives all the values in an array

```ruby
restaurant_menu = { "Ramen" => 3, "Dal Makhani" => 4, "Coffee" => 2 }
# your code here  
restaurant_menu.keys
restaurant_menu.keys.values
```


New and Fast way

Hash can also be created in the below ways.

```ruby
normal = Hash.new
usually_brown = Hash.new("brown")
```

So in the above example, the first way is creating an empty hash.In this case nil will be returned for the missing keys. But in the second example we are creating an hash with default value as "brown". So if you are accessing any key, and the value of key is not available then default value will be returned.


```ruby
normal = Hash.new
was_not_there = normal[:zig]
puts "Wasn't there:"
p was_not_there

usually_brown = Hash.new("brown")
pretending_to_be_there = usually_brown[:zig]
puts "Pretending to be there:"
p pretending_to_be_there
```

### Convenient way
The Hash::[] method is the convenient way to create a new hash by providing the key-value pairs. It can be used in two yaws.

### 1: Key-Value pairs as a Parameters
In this form, the keys and values are provided as separate parameters, alternating between key and value. 

```ruby
normal = Hash[:name, "John", :age, 25]
```

### 2: Key-Value pairs as an array
In this form, an array containing arrays of key-value pairs is provided as a single parameter 

```ruby
normal = Hash[[[:name, "John"], [:age, 25]]]
```

Another example as below.

```ruby
def artax
  a = [:punch, 0]
  b = [:kick, 72]
  c = [:stops_bullets_with_hands, false]
  key_value_pairs = [a, b, c]
  Hash[key_value_pairs]
end
p artax
```
