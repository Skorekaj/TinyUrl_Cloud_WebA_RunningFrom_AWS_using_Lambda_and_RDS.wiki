## TinyUrl Cloud Web App.

![](https://github.com/Skorekaj/TinyUrl_Cloud_WebA_RunningFrom_AWS_using_Lambda_and_RDS/blob/main/Screenshot%202024-07-01%20at%2012.56.11.png?raw=true)

In this project i'm evolving my [On-Prem TinyUrl](https://github.com/Skorekaj/TinyUrl_On-Prem-Web_App-MySQl-PhP/wiki) web app to the Cloud. It works essentially the same and is a service that allows users to shorten long URLs into more manageable, shorter links. This can be useful for sharing links on social media, in emails, or in any context where space is limited. <br>

It converts a URL from this:
<br>
(https://aws.amazon.com/lightsail/?trk=ce1f55b8-6da8-4aa2-af36-3f11e9a449ae&sc_channel=ps&ef_id=Cj0KCQjwj9-zBhDyARIsAERjds3zRvfOF4yy732JVpa6TR30L43zxiCYHzgBMP_d5Rgk9QVlbYRKcSYaAnhYEALw_wcB:G:s&s_kwcid=AL!4422!3!433803620870!e!!g!!aws%20free%20tier!9762827897!98496538463&gclid=Cj0KCQjwj9-zBhDyARIsAERjds3zRvfOF4yy732JVpa6TR30L43zxiCYHzgBMP_d5Rgk9QVlbYRKcSYaAnhYEALw_wcB)

To a URL that looks something like this:<br>
([tiny/?e4r5t](http://tiny/?e4r5t))<br>




### The project consists of:
* 1 docker image running a docker image of NginX, so that the local users can user and resolve the short url.
* AWS Lambda function that can be reached publicly from a function URL.
* RDS database instance running MySql.

### It works like this:
* In your browser, connect to the [tiny/?](http://tiny/?) URL. That will forward you to the aws function url.
* Paste the long URL you would like to convert into the "URL to be Converted:" text box.
* Press the "Go" button and Voilà, you will be presented with a TinyUrl code that can be used instead of that long horrid URL.

### The Details:
* The local docker instance runs:  docker run -dit --name "ubuntu-lighttpd-php" --rm -p 80:80 -v $(pwd):/var/www/html ubuntu:latest
* The image have been installed with, httpd and php as per: [dockerinstall.txt](https://github.com/Skorekaj/TinyUrl_Cloud_WebA_RunningFrom_AWS_using_Lambda_and_RDS/blob/main/docker-local.txt)
* AWS Lambda function that runs the Python code and generates the tiny url 5 digit code and stores the url data in RDS: [lambda_funtion.py](https://github.com/Skorekaj/TinyUrl_Cloud_WebA_RunningFrom_AWS_using_Lambda_and_RDS/blob/main/lambda_punction.py)
* AWS RDS database, that stores the URL data. [RDS setup and config](https://github.com/Skorekaj/TinyUrl_Cloud_WebA_RunningFrom_AWS_using_Lambda_and_RDS/blob/main/RDS_Setup.txt)

### Video Demo:<br>
[TinyUrl Web App, YouTube Clip](https://youtu.be/q5Wh-hpgAfk)

