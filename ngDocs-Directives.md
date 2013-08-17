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

## Standard supported JS doc directives
 * `@name documentName`
 * `@param {type} name description`
 * `@returns {type} description`
 * `@requires`
 * `@property`
 * `@desc`
 * `@dep`

The type must be in `{}` curly braces
Parameters can be made optional by putting `[name]` in square brackets
Descriptions can contain markdown

