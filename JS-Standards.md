JavaScript
==========

> All code in any code-base should look like a single person typed it, no matter how many people contributed.

Idiomatic JavaScript
-------------

When writing JavaScript, try to follow [idiomatic.js](https://github.com/rwldrn/idiomatic.js/). It's a crowd-sourced JavaScript style guide used by many open source projects and contributors -- essentially an aggregation of best practices and common sense.

Linting - Keep your code clean
-------------
Lint your code using JSHint. [CFPB-tailored JSHint options](https://github.cfpb.gov/contolini/cfpb-jshint) exist.

Naming
-------------
- Functions, variables, methods, objects and instances should be named using `camelCase`.
- Constructors and prototypes should use `UpperCamelCase`.
- Symbolic constants should use `UPPERCASE`.

Comments
--------
- Single-line statements should use // and appear either directly above or beside the line they refer to.
- Multi-line comments should use the `/* ... */` format.
- No end of block comments, ya jerk.

`=== !== ==`
----------
Unless you absolutely [know what you're doing](http://javascriptweblog.wordpress.com/2011/02/07/truth-equality-and-javascript/), favor the strict equals operator (===) over the standard equals operator (==).

Whitespace
---------

Use whitespace next to parens to promote readability:

{% highlight javascript %}
setName( name );

if ( age === 47 ) {
  ...
}

while ( age > 0 ) {
  ...
}
{% endhighlight %}
  
...with some exceptions:

{% highlight javascript %}
// Single argument string literal, no space
foo("bar");

// Functions with callbacks
foo(function() {
  // Note there is no extra space between the first paren
  // of the executing function call and the word "function"
});

// Function accepting an object, no space
foo({
  a: "alpha",
  b: "beta"
});

// Inner grouping parens, no space
if ( !("foo" in obj) ) {
  ...
}
{% endhighlight %}

Literal Notional - Don't use `new`
-------------
When creating objects and arrays, avoid the `new` operator.

Bad:

{% highlight javascript %}
var obj = new Object(),
    arr = new Array();
{% endhighlight %}

Good:

{% highlight javascript %}
var obj = {},
    arr = [];
{% endhighlight %}

Hoisting - Declare variables ASAP
-------------
Variable and function declarations in JavaScript are *hoisted,* meaning they are moved to the top of their containing scope at runtime. This code:

{% highlight javascript %}
function calculateCatAge(name, years) {
  var age = 0;
  for ( var i = years; i--; ) {
    age += 12;
  }
  var msg = "Your cat has yet to be born!";
  if ( name && age > 0 ) {
    var msg = name + " will be " + age + " cat years old after " + years + " human years have passed.";
  }
  return msg;
}
{% endhighlight %}

...is actually interpreted like this:

{% highlight javascript %}
function calculateCatAge(name, years) {
  var age, i, msg; // everything is declared way up here!
  age = 0;
  for ( i = years; i--; ) {
    age += 12;
  }
  msg = "Your cat has yet to be born!";
  if ( name && age > 0 ) {
    msg = name + " will be " + age + " cat years old after " + years + " human years have passed.";
  }
  return msg;
}
{% endhighlight %}

Thus, it's good practice to declare variables at the start of your scope with only one `var` statement and each variable on its own line:

{% highlight javascript %}
function calculateCatAge(name, years) {
  var age = 0,
      i,
      msg = "Your cat has yet to be born!";
  for ( i = years; i--; ) {
    age += 12;
  }
  if ( name && age > 0 ) {
    msg = name + " will be " + age + " cat years old after " + years + " human years have passed.";
  }
  return msg;
}
{% endhighlight %}

Coping with Scope - Use `apply()` to change a function's context
-------------
`this` refers to the global `window` object unless the function is bound to an object.

{% highlight javascript %}
function getObj() {
  return this;
}

getObj(); // returns the `window` object
{% endhighlight %}

Binding `getObj()` to the `awesomeObj` object:

{% highlight javascript %}
var awesomeObj = {
  getObj: function() {
    return this;
  }
}

awesomeObj.getObj(); // returns the `awesomeObj` object
{% endhighlight %}

Things get tricky when you start nesting functions:

{% highlight javascript %}
var teamMember = {
  name: "Stacy",
  getGreeting: function() {
    var buildGreeting = function() {
      if ( this.name ) {
        return "Sup, " + this.name;
      } else {
        return "This team member has no name!"
      }
    }
    return buildGreeting();
  }
}

teamMember.getGreeting(); // returns "This team member has no name!" because `this` refers to the global `window` object (which is probably not what you wanted to happen)
{% endhighlight %}

To fix `buildGreeting`'s context, we can alias `this`:

{% highlight javascript %}
var teamMember = {
  name: "Stacy",
  getGreeting: function() {
    var self = this;
    var buildGreeting = function() {
      if ( self.name ) {
        return "Sup, " + self.name;
      } else {
        return "This team member has no name!"
      }
    }
    return buildGreeting();
  }
}
{% endhighlight %}

Buuuuuutttt, this is bad practice! In larger applications it can cause problems and confusion.

Rather than aliasing `this`, try to use JavaScript's native [`apply()`](https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/Function/apply) method to change a function's context. jQuery's [proxy`()`](http://api.jquery.com/jQuery.proxy/) and underscore's [`bind()`](http://underscorejs.org/#bind) perform similar functionality.

Instead do this:

{% highlight javascript %}
var teamMember = {
  name: "Stacy",
  getGreeting: function() {
    var buildGreeting = function() {
      if ( this.name ) {
        return "Sup, " + this.name;
      } else {
        return "This team member has no name!"
      }
    }
    return buildGreeting.apply(this); // `apply` binds the function's context to the current object
  }
}
{% endhighlight %}

Really, using ECMAScript 5's [`bind()`](https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/Function/bind) is ideal but it's not supported < IE9.

{% highlight javascript %}
var teamMember = {
  name: "Stacy",
  getGreeting: function() {
    var buildGreeting = function() {
      if (this.name) {
        return "Sup, " + this.name;
      } else {
        return "This team member has no name!"
      }
    }.bind(this);
    return buildGreeting();
  }
}
{% endhighlight %}

jQuery stuff
----------
When using jQuery, function definitions should appear at the top of the .js file, defined outside of and before $(document).ready(). (This refers to defined functions, not anonymous ones used inside an event handler.)

Speaking of jQuery and function definitions, it's strongly preferred that complex calculations and  any code that should be testable is defined as a function outside of the $(document).ready, not written as an anonymous function inside of a jQuery event handler. Simple code (for instance, light DOM manipulations) can (and perhaps should) be handled inside of anonymous functions in jQuery event handlers.

Good:

{% highlight javascript %}
function doSomething() {
  // do a bunch of complex stuff
}

// FYI, $(function() is shorthand for $(document).ready(function()
$(function() {
  $("p").on("click", function() {
    doSomething();
  });
});
{% endhighlight %}

Bad:

{% highlight javascript %}
$(function() {
  $( "p" ).on("click", function() {
    // do a bunch of complex stuff
  });
});
{% endhighlight %}

Whitespace
----------
In general, the use of whitespace should follow longstanding English reading conventions. Such that, there will be one space after each comma and colon (and semi-colon where applicable). Braces should always appear on the same line as their preceding argument.

{% highlight javascript %}
for ( var i = 0, j = arr.length; i < j; i++ ) {
  // Do something
}
{% endhighlight %}

[Optimizing `For` Loops](http://www.phpied.com/extreme-javascript-optimization/)
----------
The `for` loop in the previous example can be optimized by decrementing the cached value in the condition parameter and omitting the final expression.

{% highlight javascript %}
for ( var i = arr.length; i--; ) {
  // Do something
}
{% endhighlight %}

As soon as i is falsy (when it equals 0), the loop with terminate.

Blocks
-----
If, else, for, while, and try blocks should always have braces, even when they are only one line long.

Never put statements on the same line as a conditional.

Bad: 

{% highlight javascript %}
if (a < b) { doSomething(); }
{% endhighlight %}

Good: 

{% highlight javascript %}
if (a < b) {
  doSomething();
}
{% endhighlight %}

Event listeners
---------------
Rather than using attributes such as onload, onfocus, onsubmit, or onclick directly in markup, we attach event listeners to these elements via unobtrusive techniques. The reasoning for this is the same philosophy that is behind not using inline style="..." declarations. So doing inextricably ties the behavior of a web page to its data, and makes maintenance more difficult.

Read more about [jQuery event listeners](http://docs.jquery.com/Events).

Event delegation
----------------
When assigning unobtrusive event listeners, it is typically acceptable to assign the event listener directly to the element(s) which will trigger some resulting action. However, occasionally there may be multiple elements which match the criteria for which you are checking, and attaching event listeners to each one might negatively impact performance. In such cases you should use event delegation instead.

Further reading about [jQuery event delegation](http://docs.jquery.com/Events/on).

Closures & Scope
----------------
To maintain proper scope for variables, it is highly recommended that self-executing anonymous function be used as a closure. For the most part, variables defined correctly using the var syntax, within the scope of a function will not add to global scope pollution. However, from time to time, you may need to access variables via two or more functions. In such cases, multiple functions can be grouped together inside a closure.

{% highlight javascript %}
  // Closure
  (function() {
    var first_variable = 'value 1';
    var second_variable = 'value 2';
     
    function first_func() {
      // Do something.
    }
     
    function second_func() {
      // Do something.
    }
  })();
{% endhighlight %}