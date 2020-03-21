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

