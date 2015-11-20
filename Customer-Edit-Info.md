# Create Order

######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#main-flow)
3. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#elements-needed)
4. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#layout-of-elements)
5. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#business-rules)
6. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/Create-Order#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/12)
The section allows for customers, to view their current information and edit it.  

---
### Main Flow
1. The **user** enters all required data >>> The **user** selects Save Order >>> The order is saved, but not awaiting.
2. The **user** enters all required data >>> The **user** selects Submit Order >>> All required data verified to be completed >>>  System checks for any data outside tolerances   >>> The order is saved and set to awaiting approval.

---
### Elements Needed
1. Data fields for customer information.
2. Verify if information being changed can be changed
3. Save button that verifies if all data is correct, verifies all required data has been entered.

---
### Layout of Elements 
1. Company Name
2. Name (First - Last)
3. Email
4. Phone
5. Username
6. Address
7. City 
8. State
9. ZIP
10. Save Button

---
### Business Rules 
All information that is deleted needs to be given alternative information, cannot delete information.
All new information that is provided needs to match the format of that information.

---
### Questions / Answers
1. **Question**
  1. Answer
