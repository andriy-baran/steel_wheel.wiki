## Linked lists
If you have a computer science background you definitely familiar with the concept of this data structure. Basically it has nodes, links between them and a pointer to head element. We are going to extend the linked list concept for the purpose of data flow control  
## Railway programming in OOP
Please see the section "[Cascade wrapping with a delegation
](https://github.com/andriy-baran/steel_wheel/wiki/Cascade-wrapping-with-a-delegation)"

## Cell pattern
This is a composition of objects inspired by biological cells. As you understand this very naive naming approach is just a metaphor intended to help you understand the essence of this pattern. 

First of all, each cell has a membrane that separates internal and external environments. Secondly, the membrane has many inputs and outputs, that help a cell to adapt to the external environment. A cell itself is represented by an internal state and a purpose to serve. Besides, it has different strategies to achieve the purpose. Finally, a cell can give off something into an external environment and get something from it. All these characteristics give us basic design rules for the new pattern. 

## Rail composite

Resuming everything above we can create a class that will implement the **Railway oriented programming** approach in **OO** fashion based on **Cell Pattern**.
```ruby
class Rail
  include SteelWheel::Composite[:controllers]
  include SteelWheel::Composite[:inputs]
  include SteelWheel::Composite[:outputs]
end
```

Please check [rail_spec.rb](https://github.com/andriy-baran/steel_wheel/blob/master/spec/steel_wheel/rail_spec.rb) for more examples