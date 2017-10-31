Welcome to the CS5551_SANTOSHGANDHIDIDDI_LAB9 wiki!

class id:12

1.Create REST services for CRUD operation in MongoDB for any one of the below mentioned use  cases:

i)Use YELP node js API to fetch the review/restaurant/business data from YELP.Yelp API forNode.js(https://github.com/olalonde/node-yelp)

ii)Use Four Square API for getting the venues of particular location.

2.Use this REST services and create Web Application which should have following features:
Page display the details according to selected use caseProvide options for update or delete data

Answer:
The main motto of the assignment is to create an application which uses an Four Square API which shows the near by restaurants for specified food and also apply crude operations on the obtained data using MongoDB. The user can save the restaurants that he sees and also can view them later by clicking a view saved videos button. This is done by using Mlab a third party site for mongoDB. The below Screenshots are the representations for the specified applications.They are as the follows:

i)First a database is created in the mlab site by using the create new button near the MongoDB deployments tab as follows

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(214).png?raw=true)

ii)Then we need to select the appropriate database and plan in this case amazon web services are selected

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(216).png?raw=true)

iii)Then we nned to select the region in which we need that

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(217).png?raw=true)

iv)Then we need to give the name for the newly created database and then press continue to create a new data base as follows:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(218).png?raw=true)

v)Now after this process we create collection in the database created:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(213).png?raw=true)

vi)Now the mongo.js is created and run with the given link at the collections page and then mongo link is run to establish a connection to the server as shown in the figure:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(219).png?raw=true)

vii)The home page is now run where the user can search the top 5 restaurants and the items in the specified city and specified item:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(215).png?raw=true)

viii)Now the user if presses the get venues button he gets the top 5 restaurants as below:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(210).png?raw=true)

ix)The user can press the save button in order to save the place and the places are updated in the database as follows:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(211).png?raw=true)

x)The user can view the saved videos by pressing the view saved videos buttons below:

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB9/blob/master/DOCUMENTATION/Screenshot%20(212).png?raw=true)
