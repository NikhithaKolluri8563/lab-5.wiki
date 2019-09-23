

ASE ASSIGNMENT 5

CONTRIBUTORS:
NIKHITHA KOLLURI – 12
PEDDAKAM DILEEP REDDY – 20

Dileep has done some development and documentation
Nikhitha has done plugin integration, firebase code and video

Introduction

Objectives:
1.	Create your own firebase account enable authentication using email and password 
2.	Plugin : Use at least one Cordova plugin. 
3.	Save the results obtained from the step -2 into any of the cloud services like firebase Real Time Database/storage to the user’s respective account such that when he login again it should display the previously stored data.
4.	Deploy the application to Web/Android/Ionic.

Features:
1.	User can create an account with this system. If he doesn’t have an account.
2.	After creating the account he can login to the system with his credentials. 
3.	After logging in, if he is an old user he can see his past locations his device is in. If he is a new user, he can get his device geolocation. He can click on the geolocation button as many times as he needs, he would get all the geolocations every second. All of them would be displayed on the screen.
Design:
1.	Technologies or languages used in this assignment are
•	Webstorm IDE
•	Npm
•	Angular CLI
•	TypeScript
•	Bootstrap
•	Geolocation plugin
•	Cordova
•	Firebase

2.	Created few pages such as Login, Home, Geolocation
 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/01Code.png?raw=true)

3.	Implemented Firebase to store the details and have used the geolocation plugin.

 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/02Code.png?raw=true)

4.	Login page of this site.
 
![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/1.png?raw=true)
5.	If user don’t have an account, he can create an account. After creating, he gets a success alert window.

  ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/2SuccessCreated.png?raw=true)

6.	After clicking on ok. The user can login using his newly created credentials. 

 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/3successLogin.png?raw=true)

7.	After logging in, a get geolocation button will be displayed. If we click on that, user will be able to get his device latitude, longitude and timestamp.
![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/4geolocation.png?raw=true)
 

8.	The user can click the button many times, it displays all the results including the past results.

 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/5againgeolocation.png?raw=true)

![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/6again.png?raw=true)


9.	We can see all the user details in the firebase database.

 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/7users.png?raw=true)

10.	If we open FireBase we can view all the geolocations of the device of all the logged in users.

 ![](https://github.com/NikhithaKolluri8563/lab-5/blob/master/Assignment5/8userdata.png?raw=true)







