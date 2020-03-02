Any component class can be in two states. The first state is when a component class is added to the main class - we call this registration. The second one is when the activation method get called. 
Let's imagine that we have some class with components defined like this.
```ruby
class Car
  include SteelWheel::Composite[:parts]
end
```
When we specify what a part like this. 
```ruby
class Car
  part :engine, base_class: E
  part :transmission, base_class: T
end
```
This classes now are _**registered**_ and we have access to them via correspond methods
```ruby
class Car
  engine_part_class #=> E
  transmission_part_class #=> T
  parts #=> {}
end
```
This is enought for most of development tasks. But, for example in case with [CWD](https://github.com/andriy-baran/steel_wheel/wiki/Cascade-wrapping-with-a-delegation-(CWD)), we need a way to specify an order of classes.
For this purpose, an activation mechanic exists. The activation functions are called like this
```ruby
class Car
  #
  # Activation order
  #
  transmission_part {}                    # 1
  engine_part do                          # 2
    def volume
      # some calculations
    end
  end

  engine_part_class #=> Class.new(E)
  transmission_part_class #=> T
  parts #=> {transmission: T, engine: Class.new(E)}
end
```