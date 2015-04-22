#URL
dry-fortress-8563.herokuapp.com/

# API
method and return value | route | url parameters or payload | notes
---- | ---- | ---- | ---- | ----
__GET__ list of sorted restaurants | /search | username, latitude, longitude, time, radius | time is optional if not given,time would be server local time, please use something like `encodeURI(new Date())` as the string parameter . Radius is also optional, if not given, will call foursquare API without radius paramter and will use radius = 500 when compute the distance score
__GET__ return a user object with his history and preference| /user/:name | | history will contain actual restaurant object instead of restaurant id
__PUT__ return the updated restaurant| /restaurant/:id | img_url(array of image urls) | duplicated urls won't be inserted. 
__POST__ status 200 OK | /select | username, restaurantId, like, date, rating, location |  like should be 1 or 0, rating is a number, location should be an object contains latitude, longitude and distance , date should be like "2015-04-18T21:16:18+0800" which contains UTC offset
__DELTE__ updated user | /user /:username /history /:id | | delete history from user
__PUT__ update history in user | /user/:name/history/:id| |{
"username": "lop",
"restaurantId": "5536f86dde76e248106c773f",
"like": "1",
  "location" : {
    "latitude": "1",
"longitude": "2",
"distance": "100"
  },
  "date" : "2015-04-21T21:26:06-04:00"
}|update history

