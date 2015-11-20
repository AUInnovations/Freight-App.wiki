# Create Order

######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#main-flow)
3. [Alternate Flows](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#alternate-flows)
4. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#elements-needed)
5. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#layout-of-elements)
6. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#business-rules)
7. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/1)
This allows the Broker, Vendor, or Returning Customer to create a new order.  

---
### Main Flow
1. The **user** enters all required data >>> The **user** selects Save Order >>> The order is saved, but not awaiting.
2. The **user** enters all required data >>> The **user** selects Submit Order >>> All required data verified to be completed >>>  System checks for any data outside tolerances   >>> The order is saved and set to awaiting approval.

---
### Alternate Flows
The **user** clicks another link on the menu bar >> Leaves **Create Order**

---
### Elements Needed
Prompt to ask if data on file is correct
Data fields for user information.
Data fields for locations.
Data fields for vehicles.
Save button that does not need to verify if all data is correct.
Submit button that verifies all required data has been entered.

---
### Layout of Elements 
Modules for each of the sections of data fields from top to bottom.
Client Info
Locations
Vehicles
Submit and Save Buttons

---
### Business Rules 
All required fields must be filled out before submit places the order in awaiting approval.

---
### Questions / Answers
1. **Should there be a save option on the create order page?  Something that's different from submit that will save info to the DB but not actually put it up for approval?  In case they cant finish the whole order at that time, but dont want to have to reenter any info.**
  1. Answer
2. **Question**
  1. Answer
