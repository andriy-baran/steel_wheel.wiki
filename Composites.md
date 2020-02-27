Speaking very generally, **composites** are the new family of classes that uses _composition_ as the main mechanism for modeling high-level domain-specific abstractions. 

Ruby implementation provides all the goodness of OOP automatically, by design. So that means you won't be able to omit abstraction, inheritance, and polymorphism when use composites. 

Let see a few examples that illustrate things 

```ruby 
class Town
  # Composition
  include SteelWheel::Composite[:buildings]
  include SteelWheel::Composite[:infrastructures]
end
```
We want _**Town**_ class to be able to manage two groups of classes (buildings & infrastructures). For this purpose, we design a small DSL that allows us to register, hold, and patch any number of classes. The way we share this DSL is implemented as dynamic modules that you add to your **Composites**
```ruby 
class Town
  class Building
    attr_reader :water_consumption_liters, :electricity_consumption_watts, :discount
    
    def initialize(water_consumption_liters = 0, electricity_consumption_watts = 0)
      @water_consumption_liters = water_consumption_liters
      @electricity_consumption_watts = elecricity_consumption_watts
    end
  end

  class Infrastructure
    def pay_for(total, discount)
      (unit_price * total) * (1 - discount.to_f)
    end
  end
end
```
We want to know the total cost of resources consumed by all buildings. So we wrote correspond classes for this.
```ruby 
class Town
  # Registration
  building :shopping_mall, base_class: Building
  building :post_office, base_class: Building
  building :railway_station, init: ->(klass, *attrs){ klass.new(200, 300)}
  building :school, base_class: Building
  infrastructure :electricity
  infrastructure :water
end
```
This is one of the methods of the DSL mentioned earlier. It allows us to name all the things we want to work with. Also, we able to give them a base class.
```ruby  
class Town
  # Inheritance / Specialization
  shopping_mall_building do
    def discount
      0.0
    end
  end

  post_office_building do
    def discount
      0.1
    end
  end

  school_building init: ->(klass, value){klass.new(value, 250)} do
    def discount
      0.5
    end
  end

  railway_station_building do
    def discount
      0.1
    end
  end

  electricity_infrastructure Infrastructure do
    def unit_price
      0.15
    end
  end

  water_infrastructure Infrastructure do
    def unit_price
      0.02
    end
  end
```
These methods were dynamically generated and this is also a part of the DSL. This will create new classes inherited from the corresponding base classes add some new methods to each of them. `Note: there are different syntaxes for this purpose`
```ruby
class Town
  def self.pay_this_month
    shopping_mall = new_shopping_mall_building_instance(500, 300)
    post_office = new_post_office_building_instance(50, 20)
    school = new_school_building_instance(300) # init block on activation
    railway_station = new_railway_station_building_instance # init block on definition

    buidings = [town_hall, post_office, school, railway_station]

    water = water_infrastructure_class.new
    electricity = electricity_infrastructure_class.new

    water_cost = buidings.map{ |b| water.pay_for(b.water_consuption_liters, b.discount)}.reduce(:+)
    electricity_cost = buidings.map{ |b| electricity.pay_for(b.electricity_consuption_liters, b.discount)}.reduce(:+)

    water_cost + elecricity_cost
  end
end
```
Now, this class can serve many purposes we want, because all the components are in one place and easy to extend.
As you see this is a good tool for sketching a new library. Also, we'll show some very handy classes for web development