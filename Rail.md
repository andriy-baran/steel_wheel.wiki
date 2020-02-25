## Railway programming in OOP
You might be familiar with the concept of **Railway oriented programming**. This is a technique came from functional programming.
In a few words, this approach means that you should have a `success` track of small sequential procedures and `error` track which is activated when one of the procedures in a `success` track can't be completed because of errors. 

There is no implementation of this concept in **OOP** fashion, but the idea feats this paradigm well. If, instead of small procedures, we put objects that can check their states. We are one step closer to the desired effect. Next, you might notice that we have a contradiction between how data are handled in **FP** and **OOP**. Small procedures pass all the context to the next procedure in a sequence. How are we going to solve this? The most convenient way **OOP** gives us is _delegation_. 

Our objects that take responsibility for some cohered data sets, and procedures, that operate over them, also, armed with a possibility to check the validity of the data they hold, should also provide access for all their attributes and results of transformations made upon this data. These artifacts will be encapsulated by the next object in a sequence, using the decoration technique. As results with every valid object in a sequence, more data will be aggregated, and more procedures will be ready for execution. The final object will own everything needed for achieving the desired results. If an object with an invalid state was detected, we should stop further decoration and handle the error. 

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

  input :params, base_class: SteelWheel::Params
  controller :context, base_class: SteelWheel::Context
  controller :action, base_class: SteelWheel::Action
  output :json, base_class: SteelWheel::Operation::Result
end
```