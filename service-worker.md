#  Progressive web app
   In this part of the project we are to make the application that we have created  into a 
   progressive web app. 

###  What are Progressive Web apps?

Progressive web apps (PWAs) are a type of web application that is designed to work seamlessly on all devices and provide users with a native app-like experience. Here are some advantages of PWAs:


###  What are the advantage of progressive web apps? 
1. Can work on all major platforms 
1. Offer a user experience that is similar to native apps, including: 
    *  the abilty to work offline 
    *  push notifcations 
    *  app like naviagtion and son
1. To improve perfomance : Load quickly and run smoothly, even in poor network connectivity.
1. Improves user engagementment sinces users are likely to go back your application; 
1: Pwa's are also discoverable through search engines and also be shared through links. 


## How do I make my app into a progressive app

 To turn  my app into ta progressive app I need to follow these steps namely:
 1. I need to ensure that my application is running on https 
 1. Need to add a web App manifest;
 1. Implement a service worker
1. Test and deploy 


 ##  Adding manifest json file 

 The web app manifest json is a file that conatins metada about your web app. It allows users to install the Pwa to their home screen and lunch it like a native app. 

**Steps to creating a manifest file.**

1. I created a manifest.json file in my public map .
1. In the file I provided the metadata of my application as  seen in the image 
    <img width="431" alt="image" src="https://user-images.githubusercontent.com/90154152/229358439-cf5bd1ad-6327-42f5-85f7-18bfb37e4596.png">

1. I then connected the manifes file to my html pages with this line of code. The code should be in the head of your html.

   <img width="336" alt="image" src="https://user-images.githubusercontent.com/90154152/229358610-7338b4d8-2682-4a53-b1c7-f61244b65e4d.png">

4. Go into your dev tool and got to your application, in your application you will see a manifest storage there you can see all the information you provided in your manifest.json file . 


## Implementing service worker
 The next to making a progressive web app is to implement a service worker in your app. 

### What is a service worker 

A service worker is a js file that  acts as proxy between the web application a


**What does a sercive worker offer?**

### Step to creating a service worker

**1. Create a service worker**
  
   I created a service worker file and place it in the root directory of my website. 

**2. Register Service worker**

  I created another file and named it register.js. In this file i registered service worker 
   by using the `navigator.serviceWorker.register()` method. This method takes the path to 
  your 
  service worker file and returns a promis. With the include method i added this file in the 
 root of all my pages. 

   
   <img width="634" alt="image" src="https://user-images.githubusercontent.com/90154152/229360537-5672b2ae-df31-4773-97ae-c43a6f669aed.png">

**3. Install Service worker**
  The next step is installing the service worker. I installed the service worker by using the install method and










  

   

 

  




