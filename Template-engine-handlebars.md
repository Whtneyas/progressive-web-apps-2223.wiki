
## Handle bars 

In this project i would like  to use handle bars s my template. During Blok tech i used ejs as my template so i would like to switch to handle bars to see how it also works. 

To install handle bars you have use the following code 

`$ npm install --save express express-handlebars`

This code imports express in the app.js 

    const express = require('express');
    const exphbs = require('express-handlebars');


To create an express app use the following code 

`const app = express();`


Configuring express-handlebars as our engine 

       app.engine('hbs', exphbs({
              defaultLayout: 'main',
              extname: '.hbs'
     }));

   app.set('view engine', 'hbs')


To reach the page we have to configure a request handler using:

     app.get('/', (req, res) => {
        res.render('home');
     });

To start listening on a port 

      app.get('/', (req, res) => {
        res.render('home');
     });

Lastly start lsitening to it on a port for your requests
      app.listen(3000, () => {
          console.log('The web server has started on port 3000');
});





















