Ruby on Rails (and probably the most of MVC frameworks) implicitly guide developers to organize the following data flow for every controller action.
![](https://github.com/andriy-baran/steel_wheel/blob/master/assets/action_diagram.png?raw=true)
1. **Input validations and preparations**
* describe the structure of parameters
* validate values
* save values via models
2. **Preparing context**
* Records lookups by IDs in parameters
* Checking for permissions to perform an action
* Checking for conditions (business logic requirements)
* Inject Dependencies
3. **Performing Action**
4. **Exposing Results/Errors**
