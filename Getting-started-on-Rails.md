At the moment the library is well tested for JSON APIs

After installation of the gem, please create a base operation class.
```ruby 
# app/operations/api/v1/application_operation.rb
class Api::V1::ApplicationOperation < SteelWheel::Operation
  include SteelWheel::Flows::ApiJson
  #
  #   Basically code above does the following configuration 
  #     from :params
  #     to :json
  #     input :params, base_class: SteelWheel::Params
  #     controller :context, base_class: SteelWheel::Context
  #     controller :action, base_class: SteelWheel::Action
  #     output :json, base_class: OpenStruct
  #
end
```
See exact code here [flows/api_json.rb](https://github.com/andriy-baran/steel_wheel/blob/master/lib/steel_wheel/flows/api_json.rb)
and correspond specs [flows/api_json_spec.rb](https://github.com/andriy-baran/steel_wheel/blob/master/spec/steel_wheel/flows/api_json_spec.rb)

At this point, you can generate your first operation 
```
$ bundle exec rails g steel_wheel:operation api/v1/piggy_banks/deposit
```
This creates file `app/operations/api/v1/piggy_banks/deposit_operation.rb` with the following structure
```ruby
class Api::V1::PiggyBanks::DepositOperation < ApplicationOperation
  params do
    
  end

  context do
    
  end

  action do
    
  end

  def on_success

  end
end
```
The operation skeleton implements [algorithm of MVC controller](https://github.com/andriy-baran/steel_wheel/wiki/Algorithm-of-MVC-controller) and provides a DSL for using it. 

In your controller call the operation like this 
```ruby
class Api::V1::PiggyBanksController < Api::V1::ApplicationController
  def move
    op = Api::V1::PiggyBanks::DepositOperation.accept(params) do |ctx|
           ctx.user = current_api_user # Extend operation context
         end
    op.call
    render op.result.to_h
  end
end
```

## Operation structure
### SteelWheel::Params
This class of ojects handles `params` validations and type coercion, based on `dry-types` and `dry-struct`

```ruby
# app/params/api/v2/icqa/move_params.rb
class Api::V1::Carts::MoveParams < SteelWheel::Params
  attribute :receive_cart_id, integer
  attribute :i_am_sure, bool
  attribute :location_code, string.default('')
  attribute :sections, struct do
    attribute :from, string
    attribute :to, string
  end
  attribute :options, array.of(struct) do
    attribute :option_type_count, integer
    attribute :option_type_value, integer

    validates :option_type_count, :option_type_value, presence: { message: "can't be blank" }
  end

  validates :receive_cart_id, :location_code, presence: { message: "can't be blank" }
end
```
Validation messages for nested attributes will look like this.
```ruby
{
  :"sections/0/id"=>an_instance_of(Array),
  :"sections/0/post/id"=>an_instance_of(Array),
  :"post/id"=>an_instance_of(Array),
  :"post/sections/0/id"=>an_instance_of(Array)
 }
```
More examples here [params_spec.rb](https://github.com/andriy-baran/steel_wheel/blob/master/spec/steel_wheel/params_spec.rb)

### SteelWheel::Context
This class of objects validates contexts and do any queries to database or 3rd party services.
```ruby
# app/contexts/api/v1/carts/move_context.rb
class Api::V1::Carts::MoveContext < SteelWheel::Context
  # Supports memoization
  memoize def receive_cart
    ReceiveCart.where(id: receive_cart_id).first
  end

  # Supports http status codes :not_found, :forbidden, :unprocessable_entity
  validate do
    errors.add(:not_found, "Couldn't find ReceiveCart with id=#{receive_cart_id}") if receive_cart.nil?
    errors.add(:forbidden, "Not allowed") if receive_cart && user.cannot?(:edit, receive_cart)
  end
end
```
More examples here [context_spec.rb](https://github.com/andriy-baran/steel_wheel/blob/master/spec/steel_wheel/context_spec.rb)

### SteelWheel::Action
Nothing special just wrapper arond context. Should have at least one method, preferable `call`
```ruby
# app/actions/api/v1/carts/move_action.rb
class Api::V1::Carts::MoveAction < SteelWheel::Action
  def call
    receive_cart.move(from, to, user)
  end
end
```