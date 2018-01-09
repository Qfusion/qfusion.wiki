The [AngelScript](http://www.angelcode.com/angelscript/sdk/docs/manual/index.html) interface has been designed to resemble Javascript as closely as possible. Due the nature of the language, this is more possible in Python than C++.

Not all aspects of libRocket/Qfusion UI are accessible from AngelScript; for example, custom decorators can only be created in C++. However the vast majority is accessible, enabling you to easily and efficiently develop the functionality of your documents.

# Embedding AngelScript

AngelScript code can be embedded into RML files. Inline responses to events are executed as AngelScript code. Functions, structures and variables can be declared or included with the `<script>` tag, then referenced from the inline code.

### Inline event responses

The AngelScript plugin for libRocket, coming with Qfusion, installs an event listener instancer to execute inline event responses as AngelScript code. For example, in the following sample the element will run the print command when it is clicked:

```html
<button onclick="console.log('Hello world!\n');" />
```

Separate lines can be separated by semi-colons like Javascript.

```html
<button onclick="console.log('Hello'); console.log(' world!\n');" />
```
Two local auto variables are accessible to inline event handlers. These are:

* *[event](../Scripting%3A%20UI%20API%20Reference#event)*: The event currently being processed (ie, the event that triggered the handler).
* *[self](../Scripting%3A%20UI%20API%20Reference#element)*: The element currently responding to the event.

```html
<button onclick="console.log(self.tagName + '\n');" />
<button onclick="console.log(event.getType() + '\n');" />
```

# Appendix

1. [API Reference](Scripting%3A%20UI%20API%20Reference)