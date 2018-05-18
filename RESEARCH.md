# Project research topics
Following are the three topics that we are considering for our project:
* Decentralized Energy System (preferred)
* Travel Management System
* Restaurant Review System

## 1) Decentralized Energy System

**Problem Statement**<br>
It has been observed that nowadays usage of solar energy is increased dramatically. Many houses in the US are producing and consuming solar energy. Solar energy usage is also done by governments in every possible means. The world is moving toward Renewable Energy Source. But there is a common problem how to use the extra energy produced in every house. As solar energy can be stored in solar cells so it can be shared with the others. But to share it there doesn't exist a robust business model.

**Proposed Solution**<br>
We propose a robust business model and an efficient platform where users can buy, sell and share the energy.

**Overview**<br>
Assume a neighborhood where certain Residents are producing energy through Solar panels or other means and can sell excess energy to Residents needing energy. The transactions would be based on coins in each Resident's account. As per a pre-determined contract and rate, the coins would be debited from the consumer and credited to the producer, for a certain billing period. Each transaction would need to be atomic and added to a Blockchain ledger for trust and verification. The network can include Banks to transact coins for Fiat currency (USD). The network can have Utility Company who can buy or provide energy through the network.

**Target Audience**<br>
- Resident of Neighbourhood
- The company owning this business
- Banks
- Utility Company
- Service Company

**Data Sources**<br>
- Composer Rest Server

**Explanation**<br>
- The Hyperledger Composer REST Server will generate a set of REST endpoints from a Hyperledger Composer Model. The endpoints can then be called from a client application to interact with a Blockchain. When the client applications call one of the REST endpoints, the REST server will then submit a transaction to the Blockchain. This transaction must be signed by a certificate to say which identity is being used to submit the transaction. When the REST server is started it must be given an identity to use and by defaults, all transactions will be signed with this identity.
- The REST server can be configured to use authentication. This allows a client application to authenticate with the REST server and then the REST server can distinguish between each of the clients.
- Target Audience - Resident may produce or buy the energy.
- Company Owning Business will monitor the activities and act as a middle agent.
- Banks will be used to convert coins to currency.
- Service Company - Service Company provides installation and maintenance of the devices in every household
- Utility Company who can buy or provide energy through the network.

## 2) Travel Management System

**Problem Statement**<br>
Most professionals book their tickets and hotels via web applications on the go and hence, the tourists would prefer to have an application that allows them to navigate easily everywhere they go. 
Here comes the need of a travel application that can include dictionaries, maps, and guides to different places of interest (cafés, restaurants, museums and other).
Also, a major advantage of a majority of the travel companies, hotels, and aviation companies is that they can also profit from brand exposure, income increase, and other factors after such an application list their brand.
So there should be an application that can cater to the needs of this domain of users.

**Proposed Solution**<br>
This web application aims to provide certain features for the aforementioned problem statement, some key points of which are as follows:
- The users can book travel tickets and hotels.
- The users can search for nearby places like restaurants, shopping malls, parks and other places of attractions.
- The Airline companies can be associated with the application by listing their schedules of flights from given location to a given destination. 
- The hotels can be associated with the application for listing their room availabilities.
- The cafes/restaurants etc can be associated with the application for nearby places and attractions.

**Target Audience/Users**<br>
- User admin
- Travellers
- Airline/Bus companies
- Cafe/Restaurant owners
- Hotels

**Data Sources**<br>
- Expedia API
- TripAdvisor API
- Maps API

## 3) Restaurant Review System

**Problem Statement**<br>
Today in the society where we have a plethora of options in choosing between the variety a market has to offer, it is quite natural for a person to get confused while making decisions. The field of RESTAURANTS is no exception. We have a lot of options when it comes to choosing the restaurant where we can have food. The application for restaurant reviews can claim to solve this dilemma by providing a medium for the people to add their restaurants and for other people to view and review information associated with that restaurant.

The application will run around 6 potential Users (including Admin and Anonymous).

**Proposed Solution**<br>
- In this application, each restaurant can either be added by a restaurant owner, by manually signing up and logging into the application or can be extracted by the OpenTable API. 
- A restaurant owner can also add information associated with the restaurant, such as its location, menu items, the price for two, contact details, etc.
- A restaurant owner can also add his/her restaurant to events, provided by an event provider.
- A restaurant owner can also add offers to his/her restaurant for the customers, provided by the offer provider.
- A customer can search for any restaurant, by name, city, state or country, and view its information. Along, with that, a customer can also favorite a restaurant, if he/she likes it and drop in reviews which can be viewed by the owner and other customers.

**Target Audience/Users**<br>
- Restaurant Owner 
- Customer
- Event Provider
- Offer Provider

**Data Sources**<br>
- OpenTable API<br>
- The endpoint of the API is:<br>
[API Endpoint](https://opentable.herokuapp.com/)

The OpenTable API is the database of the restaurants which are available across the world. The endpoint can be queried about the restaurants based on the id of the restaurant, the city of the restaurant and many other parameters.
We will be using the API to search for the restaurant by the name of the restaurant and then render the information on the page.
The user can view the details about that restaurant and then he can also write the review about that restaurant and follow the restaurant. The restaurants that will be followed by the user will be instantiated in the database so that person can view all the restaurants that he has followed or commented on.

