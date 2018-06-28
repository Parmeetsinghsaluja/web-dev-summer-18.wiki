**Problem Statement**<br>
Most tourists wish to plan their trip at prices cheaper than are available to everyone else. For this, every tourist looks forward to any coupon for the hotel they choose for their stay or car to rent for their trip.
A major advantage of a majority of the hotels and restaurants is that they can also profit from brand exposure, income increase, and other factors after such an application list their brand.
So there should be an application that can cater to the needs of this domain of users.

This web application aims to provide certain features like:
- The users can redeem coupons from various hotels.
- The users can search for nearby places like restaurants, shopping malls, parks and other places of attractions.
- The users can contact hotel/ restaurant owners and also car providers to rent a car for their trip.
- The hotels can be associated with the application for listing their availability.

<br/>

Domain Objects are<br>
- **Resturants**: Each restaurant is either extracted by the OpenTable API or manually created which can be added to our application by a registered restaurant owner.<br> -Once, a restaurant has been added by the registered restaurant owner, its information such as the name of the restaurant, its description, address, cost for two information, etc. can be viewed by other users of the application.<br> -There is also Contact Owner or View **Coupons** associated with every Restaurant, that enables the customer to contact the restaurant owner through email or view and redeem coupons available for that restaurant.<br>
- **Hotels**: Each hotel is either extracted by the Amadeus Travel Innovation Sandbox API or manually created which can be added to our application by a registered hotel owner.<br> -Once, a hotel has been added by the registered hotel owner, its information such as the name of the hotel, its description, address, cost, etc. can be viewed by other users of the application.<br> -There is also Contact Owner or View Coupons associated with every Hotel, that enables the customer to contact the hotel owner through email or view and redeem coupons available for that hotel.<br>
- **Cars**: Each car is either extracted by the Amadeus Travel Innovation Sandbox API or manually created which can be added to our application by a registered car provider.<br> -Once, a car has been added by the registered car provider, its information such as the category of the car, its description, such as air-conditioning, fuel, transmission, type, cost, availability etc. can be viewed by other users of the application.<br>
<br>-There is also Contact Provider associated with every Car, that enables the customer to contact the car provider through email and finalize the deal or viewing of the car through communication.
- **Attractions**: An anonymous user or a customer can search for attractions or points of interest of a particular location and view more information about that place by clicking on the More Info button associated with every search.

The user roles identified for the application are<br>
- **Admin**
- **Anonymous**
- **Customers**:
- A Customer can search a hotel and a restaurant by its location and check-in and check-out dates. He/she does not need to log into the application for basic viewing of the hotel or restaurant information.
- In order to view coupons from the hotel/restaurant or in order to contact the hotel/restaurant owner through email, the customer is required to log into the application.
- Once logged in, the customer can contact the hotel/restaurant owner and also redeem coupons provided by owners for their respective hotel/restaurant.
- Customers can also search attractions of a location, without logging into the application.
- Customers can also search for cars for renting for a particular location and start and end dates and contact the car provider for finalizing deals.

- **Cafe/Restaurant owners**:
- A restaurant owner can register himself/herself with the application and add their restaurant to the application.<br>
- In order to add a new restaurant in the application, the restaurant owner needs to signup with the application.<br>
- A restaurant owner can also add coupons associated with their restaurant which can be redeemed by logged in customers, hence, there is a One-To-Many relationship between the restaurant owner and the customers.<br>
- A restaurant owner can also update and delete his/her restaurant and its information.
- **Hotel Owners**:
- A hotel owner can register himself/herself with the application and add their hotel to the application.<br>
- In order to add a new hotel in the application, the hotel owner needs to signup with the application.<br>
- A hotel owner can also add coupons associated with their hotel which can be redeemed by logged in customers, hence, there is a One-To-Many relationship between the hotel owner and the customers.<br>
- A hotel owner can also update and delete his/her hotel and its information.
- **Car Providers**:
- A car provider can register himself/herself with the application and add their car to the application for renting.<br>
- In order to add a new car in the application, the car owner needs to signup with the application.<br>
- In order to finalize the deal and talk about the viewing of the car, the customer can log in and contact the car provider through email.
<br>
**Proposed API** - Amadeus Travel Innovation Sandbox and OpenTable API
<br/>

<br/>
Class Diagram Link: https://github.com/Parmeetsinghsaluja/web-dev-summer-18/blob/master/Design/Online%20Trip%20Management%20System%20Class%20Diagram.png
<br/>
Sequence Diagram Link:
 - https://github.com/Parmeetsinghsaluja/web-dev-summer-18/blob/master/Design/Online%20Trip%20Management%20System%20Sequence%20Diagram%20System%20to%20External%20Interaqction%20(1).jpeg

- https://github.com/Parmeetsinghsaluja/web-dev-summer-18/blob/master/Design/Online%20Trip%20Management%20System%20Sequence%20Diagram.jpg