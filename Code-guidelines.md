Roddy has no specific development or code style.
Here, we try to collect topics and settings, where we think, that they might be important.

== Code Format
- When it comes to code format, we use the default IntelliJ IDEA settings for Java code formatting.

== Code behaviour, structure, style...
=== What you get, when you get a Collection as a return type?
By default, we do not return a copy (neither shallow, nor deep) of the Collection object. Be careful, not to modify a, if you do not change the contents of the object.

=== Keep methods clean and simple
- If a code block is not readable, try to make a method out of it.
- Reduce size and complexity of methods, 