## TinyUrl Cloud Web App.


![](https://github.com/Skorekaj/Project-TinyUrl/blob/main/Screenshot%202024-06-23%20at%2012.58.05.png?raw=true)

In this project i'm evolving my [On-Prem TinyUrl](https://github.com/Skorekaj/TinyUrl_On-Prem-Web_App-MySQl-PhP/wiki) web app to the Cloud. It works essentially the same and is a service that allows users to shorten long URLs into more manageable, shorter links. This can be useful for sharing links on social media, in emails, or in any context where space is limited. <br>

From this:
<br>
(https://aws.amazon.com/lightsail/?trk=ce1f55b8-6da8-4aa2-af36-3f11e9a449ae&sc_channel=ps&ef_id=Cj0KCQjwj9-zBhDyARIsAERjds3zRvfOF4yy732JVpa6TR30L43zxiCYHzgBMP_d5Rgk9QVlbYRKcSYaAnhYEALw_wcB:G:s&s_kwcid=AL!4422!3!433803620870!e!!g!!aws%20free%20tier!9762827897!98496538463&gclid=Cj0KCQjwj9-zBhDyARIsAERjds3zRvfOF4yy732JVpa6TR30L43zxiCYHzgBMP_d5Rgk9QVlbYRKcSYaAnhYEALw_wcB)

To something like this:<br>
([tiny/?e4r5t](http://tiny/?e4r5t))<br>




### The build consists of:
* 1 on-prem server, where docker have been installed prior.
* 1 Docker container, running the official MySQL docker image (https://hub.docker.com/_/mysql) 
* 1 Docker container, running an Ubuntu Linux base image (https://hub.docker.com/_/ubuntu) where apache and PHP have been installed.
* SQL script to setup and create a new database (Tiny) with the relevant table (TinyUrl) to store the data. 
* index.php page that has the HTML and PHP code to run the app.


### It works like this:
* In your browser, connect to the http://tiny/ URL.
* Paste the long URL you would like to convert into the "URL to be Converted:" text box.
* Press the "Convert!" button and Voilà, you will be presented with a TinyUrl code that can be used instead of that long horrid URL.

### The Details:
* There is just one page in the web folder called index.php.
* The index.php page contains the HTML code for the form in addition to the PHP code.
* The PHP code, checks when the page is loaded if there is a "TinyUrl code" in the URL and if so looks up the code in the SQL server and if it finds a match, redirects you to the long URL. If not the form is loaded and you can generate a TinyUrl code by pasting in the long URL in the text box. The PHP code will then generate a 5 digit code that is used as a reference to the original long url and update the database so you can now use the TinyURL to get to the original url by simply pasting http://tiny/?5_digit_code

### Video Demo:<br>
[TinyUrl Web App, YouTube Clip](https://youtu.be/q5Wh-hpgAfk)

