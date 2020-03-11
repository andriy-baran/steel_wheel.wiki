Basically, the Operation class is a successor of a [Rail](https://github.com/andriy-baran/steel_wheel/wiki/Rail), moreover, it holds some number of instances of the [Rail](https://github.com/andriy-baran/steel_wheel/wiki/Rail). It has one specific role is to give the way to compose different flows by combining several [Rail](https://github.com/andriy-baran/steel_wheel/wiki/Rail) objects. This ability is provided via **branches** and **dispatch nodes**. 

**Dispatch nodes** operate on the current context to define which branch should be activated and do not add any data or functions to it. They pick the corresponding branch, execute it, and push the resulted context to the next step. If an error happens on any step they are propagated to the main flow and proceeded there. Speaking other words dispatcher choose and insert an optional linked list (**branch**) into the main linked list (**operation**). 

The **branch** itself should be the instance of [Rail](https://github.com/andriy-baran/steel_wheel/wiki/Rail) class to execute its role properly. 
```ruby
class SteelWheel::Operation < SteelWheel::Rail
  include SteelWheel::Composite[:branches]
  
  controller :start
  controller :finish
  branch :left, base_class: SteelWheel::Rail # Option 1
  branch :right, base_class: SteelWheel::Rail # Option 2

  start_controller do # executed first
    def a
      'b'
    end
  end

  dispatch do |ctx| # this will be executed afterward 
    cxt.a == 'a' ? :left : :right # Should return a name of a branch
  end

  finish_controller {} # this will be the last
  left_branch {} # executed[Rail](https://github.com/andriy-baran/steel_wheel/wiki/Rail) on dispatch
  right_branch {} # executed on dispatch
end 
```

Please see [operation_spec.rb](https://github.com/andriy-baran/steel_wheel/blob/master/spec/steel_wheel/operation_spec.rb) for more examples