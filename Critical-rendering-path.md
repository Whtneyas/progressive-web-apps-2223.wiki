

# What is Critical rending path? 

The Critical Rendering Path (CRP) refers to the sequence of steps a browser takes to render a webpage. The ultimate goal of the critical rendering path is to deliver a fully rendered webpage to the user as quickly as possible.


How  do i test my performances of my application? 

To be able to test my performances. I used the dev tools in my chrome browser to execute this performances. In the dev tools you will find the lighthouse, in the lighthouse you can find the overview of your performances.

### Accessibility testing.

The headings are not in good order so 1 had to fix this. After changing it i still had the same percentage.

<img width="763" alt="image" src="https://user-images.githubusercontent.com/90154152/229907868-3b947377-218c-43ba-8fcf-6bbaa9a69581.png">

Minimising css - Css-Minify '

CSS minify extension typically works by analyzing the CSS file and removing any unnecessary spaces, line breaks, and comments. It also sometimes shortens or renames class and ID names to further reduce file size. I installed this extension form vscode and with ctrl + shift i opened the command panel and searched for the extension and by clicking on it i get a ccopy of the minified css in my css folder 





 Html Minifier 

An HTML minifier is a tool or program that removes unnecessary characters from HTML code without changing its functionality. The purpose of HTML minification is to reduce the file size of HTML documents, which can lead to faster page load times and improved website performance.HTML minifiers typically remove whitespace, comments, and other unnecessary characters from HTML code. I required the minifier in my server . in de middleware you can choose options you want the server to have in mind when minifying the html.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/90154152/229917565-b0aa3c96-ca06-4aa7-b5a5-8c5dd9f4a3cd.png">

<img width="300" alt="image" src="https://user-images.githubusercontent.com/90154152/229917758-73f71bf6-1eff-4143-8796-1cfd9419557e.png">

After minifying my html i got a 100% performance 


<img width="622" alt="image" src="https://user-images.githubusercontent.com/90154152/229918877-63193cc2-dc90-4ed2-b604-f50b0cc30e43.png">


### Caching control 

Caching control is a way to make websites load faster by telling web browsers how long to store images and pages on your computer so they don't need to be downloaded again every time you visit a website. Developers can specify how long to store these items and when to remove them using special instructions called HTTP headers. This helps make websites load faster and reduces the amount of data that needs to be sent over the internet.The code iused to ensure that this happens is . 

   let options = { maxAge: '2y' }
   app.use(express.static('public', options))







 









