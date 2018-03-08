### **CS5590 APS - Programming for Web/Cloud based Application**
### **ASSIGNMENT 3**
### Task: 
1.	 Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API)
A.	First, we have to create a project in https://console.developers.google.com and get the API key in-order to access the YouTube. 

Then I have created a UI where user enters the key he wants the videos. The main page looks like: 
![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/Home.png)
Then users enter the keyword in the text box and hit on get Videos. The respective videos are displayed, internally the JavaScript calls the YouTube API using $http request and the API key which we have already created. 
![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/API%20CALL-youtube.png)
If the user enters “sachin” in the text box and hits enter, it displays the most popular sachin videos. The $http.get calls the uri with the Key and returns the json object which contains the results.
![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/YoutubeAPI-results.png)

**2. Get the twitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts**
**-and-users/follow-search-get-users/overview) and visualize them through D3.JS**
A. First, we must create an application in https://apps.twitter.com/ in-order to access twitter. Click on” Create New App” button and give
1) Description
2) Name
3) Website i.e., http://127.0.0.1 which is our localhost

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/app-twitter.png)

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/twitter-app.png)

And finally click on “create your Twitter application” to get the Cosumer key and Consumer Secret.
Next you need to generate Token keys by clicking on “Generate my Access Token and Access Secret” button

Next you must generate OAuth authentication to access Twitter

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/oauth.png)
Finally use this all Generated keys to call “twt.get(‘friends/ids’, function (error, tweets, response) {“ gives gets returns a collection of users that the specified user follows. The call is made in app.js
![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/twitter-js.png)

To use require(‘twitter-oauth’), we have install twitter-oauth using “npm install twitter-oauth”.

We get the json file with list of followers, then we send the json to d3.json to Drag and Drop, Zoomable, Panning, Collapsible Tree with auto-sizing.

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab3/followers.png)

### **REFERENCES**
* https://github.com/d3/d3/blob/master/API.md
* https://en.wikipedia.org/wiki/D3.js
* https://www.udacity.com/course/data-visualization-and-d3js--ud507
* https://www.dashingd3js.com/table-of-contents
* https://github.com/d3/d3/

