# Project research topics
Following are the three topics that we are considering for our project:
* Decentralized Energy System (preferred)
* Travel Management System
* Restaurant Review System

## 1) Decentralized Energy System

**Problem Statement**  
It has been observed that nowadays usage of solar energy is increased dramatically. Many houses in the US are producing and consuming solar energy. Solar energy usage is also done by governments in every possible means. The world is moving toward Renewable Energy Source. But there is a common problem how to use the extra energy produced in every house. As solar energy can be stored in solar cells so it can be shared with the others. But to share it there doesn't exist a robust business model.

**Proposed Solution**<br>
We propose a robust business model and an efficient platform where users can buy, sell and share the energy.

**Overview**<br>
Assume a neighborhood where certain Residents are producing energy through Solar panels or other means and can sell excess energy to Residents needing energy. The transactions would be based on coins in each Resident's account. As per a pre-determined contract and rate, the coins would be debited from the consumer and credited to the producer, for a certain billing period. Each transaction would need to be atomic and added to a Block chain ledger for trust and verification. The network can include Banks to transact coins for Fiat currency (USD). The network can have Utility Company who can buy or provide energy through the network.

**Target Audience**<br>
Resident of Neighbourhood, Company owning this business, Banks, Utility Company, Service Company

**Data Sources**<br>
Composer Rest Server

**Explanation**<br>
The Hyperledger Composer REST Server will generate a set of REST endpoints from a Hyperledger Composer Model. The endpoints can then be called from a client application to interact with a Blockchain. When the client applications call one of the REST endpoints, the REST server will then submit a transaction to the Blockchain. This transaction must be signed by a certificate to say which identity is being used to submit the transaction. When the REST server is started it must be given an identity to use and by defaults, all transactions will be signed with this identity.
The REST server can be configured to use authentication. This allows a client application to authenticate with the REST server and then the REST server can distinguish between each of the clients.
Target Audience - Resident may produce or buy the energy.
Company Owning Business will monitor the activities and act as a middle agent.
Banks will be used to convert coins to currency.
Service Company - Service Company provides installation and maintenance of the devices in every household
Utility Company who can buy or provide energy through the network.

## 2) Travel Management System