
#  Uglify.js

Uglify.js is a popular JavaScript library used for minifying and compressing JavaScript code. It is an open-source tool that can help optimize the performance of your web applications by reducing the file size of your JavaScript code.

## Why use Uglify.js?

One of the main reasons to use Uglify.js is to improve the loading time of your web pages. By reducing the size of your JavaScript code, you can improve the performance of your website and provide a better user experience to your visitors.

Another reason to use Uglify.js is to protect your JavaScript code from being copied or stolen. Uglify.js can obfuscate your code, making it more difficult for others to read and understand.

### How to use Uglify.js?

You can install it using NPM, a package manager for JavaScript, by running the following command in your terminal:

         npm install uglify-js --save-dev

Once you have installed Uglify.js, you can use it to minify your JavaScript code by running the following command in your terminal: 


      uglifyjs input  -o output.js -c -m

In this command, input.js is the name of the JavaScript file you want to minify, and output.js is the name of the minified file that will be created. 

- The -c flag tells Uglify.js to perform code optimizations,
- The -m flag tells it to mangle the variable names in your code.










