#Vendor Bidding System
######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#main-flow)
3. [Alternate Flows](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#alternate-flows)
4. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#elements-needed)
5. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#layout-of-elements)
6. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#business-rules)
7. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/User-Story-Template#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/60)
General overview of the Vendor bidding system, though this is more so like Amazon from meetings with client then what was initially thought, which was a bidding system akin to eBay. This description encompasses all parts on how and what users can or cant see when entering this part of the system

---
### Main Flow
[Vendor Flow] Vendor accesses page from their own account information page, button or tab could be called "Order Bidding" >>> Upon entering this page, Vendor is displayed Leads (that have been approved by the Broker) >>> These Orders have small but important information displayed (such as location, destination, vehicle(s) and type of vehicle), but a small text saying "Expand" under either order ID or order name can be clicked on to expand to show more detail pertaining to that particular order [another method could be simply opening another page when "Expand" is clicked on] >>> To actually bid on an order, Vendor should not need to "Expand" order, rather there should be a large button "Bid" near Order ID that allows Vendor to enter a price for that specific order >>> After a price is entered, that Orders "Bid" button is changed to "Bid Sent" >>> The bid is sent to the broker for approval, if a price is rejected the Vendor can again bid on the Order (if another Vendor has not won the order), if the price is accepted that Order information is displayed in Vendors Order History page (and subsequently removed from the Vendor Bidding Page) 

---
### Alternate Flows
[Broker Flow] Broker sees what Vendor sees but instead of bidding on an Order >>> Broker receives a Bid from a Vendor to the related Order [Either a popup message or a highlighted "Bid" button constitutes a Bid for an order has been placed  for which the Broker replies to] >>> If Broker Accepts the Bid, that Order has now become that Vendors Order and is removed from the Bidding System >>> If rejected, the System is same as before the Bid was placed

[Customer Flow] The Customer can not see the Bidding System, but when a Bid is accepted on a order, that particular order status is updated in Customers Status Page

---
### Elements Needed
Order ID or Order name, some general information about an Order, "Bid" key for Vendors [which pops up a text field that a Vendor can enter for price]

---
### Layout of Elements 
A list of Orders is displayed, Sorted by ID or Name, other columns include more information about that order, to the far right of all this information is the "Bid" key, which allows Vendors to submit their price 

---
### Business Rules 
History to show either or both the broker and Admin information about all Orders that have taken place, including final price, Vendor who was in charge, customer information

When Vendor bids on Order, the text field only takes in certain characters (only numbers)

---
### Questions / Answers
1. **Can a Vendor cancel a placed Bid (before Broker accepts or rejects it)?**
  1. Answer
2. **Can a Broker make an "counteroffer" on a Vendor placed Bid?**
  1. Answer
3. **Can a Vendor cancel an Accepted Bid?**
  1. Answer

