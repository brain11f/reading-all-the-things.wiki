Chapter 8 json & ajax synopsis

JSON stands for javascript object notation and ajax is asynchronous JavaScript and XML. AJAX is the protocol where a call can be made to some other computer and your program will continue to execute while waiting for a response.  

JSON is a javascript object that is transmitted as a string. Which is why JSON must be parsed after receiving it. Something to be aware of is cross-domain requests which are not allowed by the browser for various security reasons . I found wikipedia actually has a great short article on this https://en.wikipedia.org/wiki/Same-origin_policy.

JSON vs JSONP. JSONP semantically is identical to JSON with the exception it has a string at the beginning and it is wrapped in parenthesis. The result is a call back function that can get around the same origin response. 

AJAX and forms. Very common use of AJAX is sending form data back to a server. To do this we will need to familiarize ourselves with the HTTP protocols .post() and .get(). .post() takes a url, data, callback function and type.

.get(url, function(data) {

})

.post() works the same way buts is sending data to the sever. 

To move deeper into this subject. AJAX opens the door to asynchronous programing which is a huge door. The program does not have to wait for any single task to finish before moving onto a new one. Taking advantage of this will allow your to write faster programs that take advantage of the time between network calls. A example of this would be to load up the next view while a user fills out a form. On the submission of that form the next view is shown to the user.