* **Namespace distributed code**  
  You shouldn't worry about prefixing internal code, but anything you plan to OpenSource should be namespaced
  * The `ng-` is reserved for core directives
  * Purpose-namespacing (`i18n-` or `geo-`) is better than owner-namespacing (`djs-` or `igor-`)
* **Only use `.$broadcast()`, `.$emit()` and `.$on()` for atomic events**  
  Events that are relevant globally across the entire app (such as a user authenticating or the app closing). If you want events specific to modules, services or widgets you should consider Services, Directive Controllers, or 3rd Party Libs
  * `$scope.$watch()` should replace the need for events
  * Injecting services and calling methods directly is also useful for direct communication
  * Directives are able to directly communicate with each other through directive-controllers
* **Support `{{}}` in all string attributes using `$attrs.$observe()`**  
  When building a directive that supports string-value-only attributes, always allow the user to provide expressions, like `ng-href` and `ng-src`.
* **Extend directives by using Directive Controllers**  
  You can place methods and properties into a directive-controller, and access that same controller from other directives. You can even override methods and properties through this relationship
* **Subscribe to `$scope.$on('$destroy', ...)` events**  
  When a controller or directive is destroyed, it emits an event right before. This is where you are given the opportunity to tear down your plugins and listeners and pretty much perform garbage collection. Sometimes expecting angular to do all the work isn't enough.
* **Module your code properly**  
  When modules first came out, people started doing `app`, `app.controllers`, `app.views`, `app.services`. This is just wrong. It doesn't benefit anything to slice your app across horizontals. If you take out controllers, your app won't work, and the same goes for the others. Instead, group your code into related bundles: `app.users`, `app.projects`. Place your related directives, controllers, services etc together, and even add route definitions to those modules. This way if you remove a module, your app will still work, just missing a chunk.