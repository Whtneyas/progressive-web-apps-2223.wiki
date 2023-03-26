## What is EJS ?
Ejs is a templating engine used by Nodejs. It is a simpple language that is used to to generate Html markup with plain js. 

### Uses of EJS ? 

- Minimizes your code 
- Injects data into an html template on the client side.
- Helps to embed Js into html 

### Syntaxes for ejs 

* <% 'Scriptlet' tag, for control-flow, no output
* <%_ ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it
* <%= Outputs the value into the template (HTML escaped)
* <%- Outputs the unescaped value into the template
* <%# Comment tag, no execution, no output
* <%% Outputs a literal '<%'
* %> Plain ending tag
* -%> Trim-mode ('newline slurp') tag, trims following newline
* _%> ‘Whitespace Slurping’ ending tag, removes all whitespace after it


## How to use Ejs? 

In order to use Ejs template engine. You would have to first 

### Step 1 

**Install ejs with this simple line of code in your terminal **

       npm install ejs --save 

### Step 2 

Second step is to set express as Node js web application server. To install express use the command 

      npm install express

Setting Ejs as template engine 

![image](https://user-images.githubusercontent.com/90154152/227793952-7f6dc71c-9d94-4f04-b4e9-bc40dd3d6880.png)


![image](https://user-images.githubusercontent.com/90154152/227793903-2379c239-c4a3-418a-a6af-c373a58edc12.png)

### Step 3

**Rendering a page **

I made an ejs file and rendered this with a router. You can also use app.get for the routes. But after learning going deeper into it i decided to use router. You will find more on how routing works [here](https://github.com/Whtneyas/progressive-web-apps-2223/wiki/Routing)

![image](https://user-images.githubusercontent.com/90154152/227794125-f4bf9261-4f22-49e3-b081-46943b8d1b29.png)




## Include . For each function

The include call requires the filename option. In my project i wanted to have all the headers on the all the pages so i made a different ejs file for the header and head and included it in all my pages. 


![image](https://user-images.githubusercontent.com/90154152/227795907-d50726d8-48c1-45a7-8b59-6c54da1cec24.png)



   