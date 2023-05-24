
Before starting with the Ruby, let's discuss about IRB.

### IRB

IRB is the short form of "Interactive Ruby". irb is basically a Ruby module(tool), which lets you enter Ruby code interactively and see the results immediately.

To open irb in the terminal, you just need to type the rib as shown in the below example.

<pre>
Paikers-MBP $ irb
3.0.0 :001 >
3.0.0 :002 > name = "Hello Ruby!"
 => "Hello Ruby!"
3.0.0 :003 > name.length
 => 11
3.0.0 :004 >
</pre>


### Let's talk about objects and methods


In Ruby everything is an object. Means in the below code snippet `1` is an object. And because it is an object, So you can invoke methods on it. So, in the below code we are executing the **size** and **negative** methods on this object.

<pre>
3.0.0 :011 > 1.size
 => 8
3.0.0 :012 > 1.negative?
 => false
3.0.0 :013 >
</pre>


To invoke methods on an object, We need to know, which methods this object supports?
So, In order to know the illegible methods on an object, we can invoke the **methods** and we will get the list of all applicable methods. 

<pre>
3.0.0 :016 > 1.methods
 => [:next, :**, :<=>, :<<, :>>, :<=, :>=, :==, :===, :upto, :[], :chr, :-@, :numerator, :denominator, :rationalize, :gcd, :lcm, :gcdlcm, :%, :&, :*, :+, :inspect, :-, :/, :ord, :size, :succ, :<, :>, :to_int, :bit_length, :even?, :odd?, :to_s, :to_i, :to_f, :to_r, :coerce, :div, :divmod, :modulo, :remainder, :^, :fdiv, :magnitude, :abs, :integer?, :zero?, :floor, :ceil, :round, :truncate, :allbits?, :anybits?, :nobits?, :downto, :times, :pred, :pow, :digits, :|, :~, :+@, :eql?, :arg, :rectangular, :rect, :polar, :real, :imaginary, :imag, :abs2, :angle, :phase, :conjugate, :conj, :to_c, :singleton_method_added, :i, :real?, :nonzero?, :finite?, :infinite?, :clone, :step, :negative?, :positive?, :quo, :dup, :clamp, :between?, :taint, :tainted?, :untaint, :untrust, :untrusted?, :trust, :methods, :singleton_methods, :protected_methods, :private_methods, :public_methods, :instance_variables, :instance_variable_get, :instance_variable_set, :instance_variable_defined?, :remove_instance_variable, :instance_of?, :kind_of?, :is_a?, :method, :public_method, :public_send, :singleton_method, :define_singleton_method, :extend, :to_enum, :enum_for, :=~, :!~, :nil?, :respond_to?, :freeze, :object_id, :send, :display, :frozen?, :class, :then, :tap, :yield_self, :hash, :singleton_class, :itself, :!, :!=, :equal?, :instance_eval, :instance_exec, :__id__, :__send__]
3.0.0 :017 >
</pre>

But `1.methods` gives all the methods in execution result are not sorted. To get these methods sorted in alphabetically order we need to invoke the sort method as below.

<pre>
3.0.0 :021 > 1.methods.sort
 => [:!, :!=, :!~, :%, :&, :*, :**, :+, :+@, :-, :-@, :/, :<, :<<, :<=, :<=>, :==, :===, :=~, :>, :>=, :>>, :[], :^, :__id__, :__send__, :abs, :abs2, :allbits?, :angle, :anybits?, :arg, :between?, :bit_length, :ceil, :chr, :clamp, :class, :clone, :coerce, :conj, :conjugate, :define_singleton_method, :denominator, :digits, :display, :div, :divmod, :downto, :dup, :enum_for, :eql?, :equal?, :even?, :extend, :fdiv, :finite?, :floor, :freeze, :frozen?, :gcd, :gcdlcm, :hash, :i, :imag, :imaginary, :infinite?, :inspect, :instance_eval, :instance_exec, :instance_of?, :instance_variable_defined?, :instance_variable_get, :instance_variable_set, :instance_variables, :integer?, :is_a?, :itself, :kind_of?, :lcm, :magnitude, :method, :methods, :modulo, :negative?, :next, :nil?, :nobits?, :nonzero?, :numerator, :object_id, :odd?, :ord, :phase, :polar, :positive?, :pow, :pred, :private_methods, :protected_methods, :public_method, :public_methods, :public_send, :quo, :rationalize, :real, :real?, :rect, :rectangular, :remainder, :remove_instance_variable, :respond_to?, :round, :send, :singleton_class, :singleton_method, :singleton_method_added, :singleton_methods, :size, :step, :succ, :taint, :tainted?, :tap, :then, :times, :to_c, :to_enum, :to_f, :to_i, :to_int, :to_r, :to_s, :truncate, :trust, :untaint, :untrust, :untrusted?, :upto, :yield_self, :zero?, :|, :~]
3.0.0 :022 >
</pre>


### Invoking methods with arguments

As the name suggests, we are executing the method 'index' with argument 'paper'.
This method is giving the index of the element 'paper' in the given array.

<pre>
3.0.0 :002 > ['rock','paper','scissors'].index('paper')
 => 1
3.0.0 :003 >
</pre>

In the below code we are invoking the 'between' method with two arguments '1' and '3'.
This methods is checking if the given object is in between '1' and '3'.

<pre>
`3.0.0 :004 >
3.0.0 :005 > 2.between?(1,3)
 => true
3.0.0 :006 >
</pre>


### Syntactic Sugar for Special Methods

Special Methods

There are two different ways to execute some special methods like below.

<pre>
3.0.0 :009 > 4.+(3)
 => 7
3.0.0 :010 > 4+3
 => 7
3.0.0 :011 >
</pre>


So, technically `4.+(3)` and `4+3` gives the same results.

Let's take the another example in the below code.

<pre>
3.0.0 :014 > words = ["foo", "bar", "baz"]
 => ["foo", "bar", "baz"]
3.0.0 :015 > words[1]
 => "bar"
3.0.0 :016 >
</pre>


<pre>
3.0.0 :020 > words = ["foo", "bar", "baz"]
 => ["foo", "bar", "baz"]
3.0.0 :021 > words.[](1)
 => "bar"
3.0.0 :022 >
</pre>

So, in these two code snippets `words[1]` and `words.[](1)` are same.
These are two ways to execute methods.

