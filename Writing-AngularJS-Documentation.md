The AngularJS project uses a form of [jsdoc](http://usejsdoc.org/) for all of its documentation.

This means that all the docs are stored inline in the source code and so is kept in sync as the code changes.

It also means that since we generate the documentation from the source code, we can easily provide version
specific documentation, by simply checking out a version of AngularJS and running the build.

## Using `ngdoc`
The flavour of jsdoc used by AngularJS is called ngdoc and is parsed by a nodejs utility stored in the AngularJS project itself under the `/docs/src` folder.  There are test specs for this utility in `/docs/spec`.  The documentation is best built using grunt:

```
grunt release
```

This will generate all the AngularJS distribution files and also the documentation.  Look for them inside `/build/docs`.

*Note: ngdoc and its processing utility is only related to the documentation of the AngularJS project and is not part of the AngularJS distribution JavaScript files.*

### Standard supported jsdoc directives
The ngdoc utility has basic support for many of the standard jsdoc directives.  But in particular it is
interested in the following directives:

* `@name name` - the name of the ngdoc document
* `@param {type} name description` - describes a parameter of a function
* `@returns {type} description` - describes what a function returns
* `@requires` - normally indicates that a JavaScript module is required; in an Angular service it is used to describe what other services this service relies on
* `@property` - describes a property of an object
* `@description` - used to provide a description of a component in markdown
* `@link` - specifies a link to a URL or a type in the API reference
* `@example` - specifies an example that will be formatted as a code block
* '@deprecated` - specifies that the following code is deprecated and should not be used
* `@this` - specifies what `this` refers to in the context of a documented function


The `type` must be wrapped in `{}` curly braces; e.g. {Object|Array}
Parameters can be made optional by putting the `[name]` in square brackets; e.g. `@param {boolean} [ownPropsOnly=false]`
Descriptions can contain markdown formatting

### AngularJS specific ngdoc directives
In addition to the standard jsdoc directives, there are a number that are specific to the Angular
code-base:

* `@ngdoc` - specifies the type of thing being documented. See below for more detail.
* `@scope` - specifies that the documented directive will create a new scope
* `@priority` - specifies the documented directive's priority
* `@animations` - specifies the animations that the documented directive supports
* `@methodOf type` - links a method to the object/service where it is defined
* `@propertyOf type` - links a property to the object/service where it is defined
* `@eventOf type` - links a method to the object/service where it is defined
* `@eventType emit|broadcast` - specifies whether the event is emitted or broadcast

### The `@ngdoc` Directive
This directive helps to specify the template used to render the item being documented.  For instance,
a directive would have different properties to a filter and so would be documented differently.  The
commonly used types are:

* `overview` - Give an overview of the file/module being documented
* `interface` - Describe the interface of an object or service, specified by the @name directive.   *(abstract: use `@object` or `@service` instead)*
  * `service` - Describe an AngularJS service, such as `$compile` or `$http`, for instance.
  * `object` - Describe a well defined object (often exposed as a service)
    * `function` - Describe a function that will be available to other methods *(such as a helper function within the ng module)*
    * `method` - Describe a method on an object/service
    * `property` - Describe a property on an object/service
    * `event` - Describe an AngularJS event that will propagate through the `$scope` tree.
* `directive` - Describe an AngularJS  directive
* `filter` - Describe an AngularJS filter
* `inputType` - Describe a specific type of AngularJS input directive (such as `text`, `email` or `checkbox`)
* `error` - Describe a minErr error message

In addition there is support for the following `@ngdoc` types. But they do not seem to appear in the 
current documenation:
* `parameters`
* `returns`
* `this`
* `directiveInfo`


## Writing examples and e2e scenarios
It is possible to embed examples in the documentation along with appropriate e2e scenarios.  These
examples and scenarios will be converted to runnable code within the documentation.  So it is important
that they work correctly.  To ensure this, all these e2e scenarios are run as part of the automated test
tasks in Travis and the CI server.

```
@section [file.ngdoc]
@section api ...
@ngdoc
@example
{@type type [url]}
{@link url [title]}

<example module="..." deps="..." animation="true|false"> <!-- Create a new example scenario -->
  ...
</example>

<pre>...</pre>

<doc:example module="...">
  ...
  <doc:source>
    ...
    <script></script> <!-- Contents will be extracted into a script.js file -->
    ...
    <style></style> <!-- Contents will be extracted into a style.css file -->
    ...
  </doc:source>
  ...
  <file src="..." tag="..." name="...">
    ... <docs tag="...">...</docs> ...
  </file>
  ...
</doc:example>

<file src="..." tag="..." name="...">
  ... <docs tag="...">...</docs> ...
</file>

<docs tag="...">...</docs>
```