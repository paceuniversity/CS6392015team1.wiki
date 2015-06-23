## What is/are the problem/s you want to solve? Please provide background based on research. 

For our application project, we decided to create JAVA FIX.  Java Fix is an application that is mainly used for people who love to drink coffee during the day, especially the people of New York City.  Studies show that New Yorkers drink 7 times more coffee than the people of any other city (http://www.businessinsider.com/infographic-new-yorkers-drink-seven-times-more-coffee-than-everyone-else-2012-5).  Studies also show that drinking coffee first thing in the morning is not as beneficial to your energy levels as it could be at other various times during the day.  As the times of peak cortisol levels in most people are between 8-9 am, 12-1 pm and 5:30-6:30 pm. Timing your “coffee breaks” (an apt term) between 9:30-11:30 and 1:30 and 5:00 takes advantage of the dips in your cortisol levels when you need a boost the most (http://www.forbes.com/sites/anthonykosner/2014/01/05/why-the-best-time-to-drink-coffee-is-not-first-thing-in-the-morning/).  Of course, everyone’s body clocks are different and the times you need the extra boosts everyday will vary but, wouldn’t it be nice if there was something to help you along the way?  Since New Yorkers drink so much excess coffee, are they drinking too much?  Too much caffeine can have a very negative affect on the body and studies show that an adult should have no more than 400mg of caffeine per day.  That’s only four cups a day.  When you walk into Starbucks and grab that Venti Blond Roast, that’s 20fl oz. of coffee and 410 fl. oz.  of caffeine (http://www.caffeineinformer.com/the-complete-guide-to-starbucks-caffeine) which is already over at the maximum recommended caffeine per day.   People are unaware of the health hazards too much caffeine can do to your body such as insomnia, nervousness, restlessness, irritability, increased heart rate, and muscle tremors (http://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/in-depth/caffeine/art-20045678). Don’t forget about your espresso shots.  Each one of those is 64mg of caffeine and make it a double to 128mg

## Who are the users you are targeting? Please use a Persona to describe your users and draw a picture of your target user. 

Java Fix is for Todd.  Todd works in downtown Manhattan and owns an android phone.  He earns $90,000.00 per year.  He has 3 to 4 cups of coffee per day and sometimes takes an espresso shot.  He loves coffee and goes to different coffee places around his work area.  He enjoys hot, iced, and espresso.  Todd also promotes a healthy lifestyle and takes care of his physique and exercises 3 days a week.  Todd need a way to track his coffee and caffeine intake during the day, as well as find coffee shops near him, and help him figure out which time of the day he needs his next cup to achieve the best boost from his cup of coffee.

## What are the major features of the solution? List the features.

•	User puts in zip code and up comes places to get coffee near him
•	Alarm like system to let him know the best time to drink his next cup
•	Keeps track of amount of caffeine
•	User enter cups of coffee and fluid ounces
•	Keeps a record of coffee places the user goes to daily

## How is this solution unique? How does it relate to existing solutions on the market? What are 5 solutions similar or related to what you want to do in the Google Play Store. Do the research and know that you probably not reinventing the wheel!

A lot of health apps already keep track of amount of caffeine and fluid ounces of beverages in the app store. Users can overlook the caffeine portion because the main purpose of the health apps is to track your calories.   Our Java fix app is more defined to just coffee and espresso.  Our app can relate to the working individual who loves to drink coffee and will be the first thing he/she opens in her phone when the time comes that they need an extra boost. Other coffee apps that our out there are similar to MyCoffeeShop, where you can run your own coffee shop and customize it.  Of course big companies like Starbucks and Dunkin Donuts have their own apps to display their menu and coffee options.  

## What technologies, APIs etc will you be using to develop this solution? Provide links and explanations.

We intend to use Android Studio for developing our application. As a result preliminary research and analysis we have identified the following APIs which might be used in our application,
 
Nearby search API for looking up coffee places at the zipcode provided by the user.
https://developers.google.com/places/webservice/search
 
Criteria like output type, latitude, longitude of the search location, radius of search and one or more keywords for the search has to be provided as parameters for this API.

Zipcode API for parsing the zipcode provided by the user into its latitude and longitude.
https://www.zipcodeapi.com/rest/<api_key>/info.<format>/<zip_code>/<units>
 
Parameters for this API are the output format, Zip code and Units in which the latitude and longitude of the location is required, has to be specified.
