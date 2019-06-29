### Tutorial: How to set up React, webpack, and Babel 7 from scratch (2019)
  * Url:	https://www.valentinog.com/blog/babel/

React components are mostly written in JavaScript ES6. ES6 is a nice improvement over the language but older browsers cannot understand the new syntax. Take the class keyword for example. Stateful React components are declared as classes.  So for getting ES6 to work in older browser we need some kind of transformation.

And that transformation is called **transpiling**. Webpack doesn’t know how to transform ES6 JavaScript to ES5 but it has this concept of **loaders**: think of them as of **transformers**. A webpack loader takes something as the input and produces something else as the output.

**babel-loader** is the Webpack loader responsible for taking in the ES6 code and making it understandable by the browser of choice.

Obviously babel-loader makes use of Babel. And Babel must be configured to use a bunch of presets:

* **babel preset env** for compiling Javascript ES6 code down to ES5 (please note that babel-preset-es2015 is now deprecated)
* **babel preset react** for compiling JSX and other stuff down to Javascript
