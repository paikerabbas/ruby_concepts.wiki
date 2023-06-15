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

