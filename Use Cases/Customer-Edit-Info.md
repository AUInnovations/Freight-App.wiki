# Customer Edit Info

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
1. The **customer** navigates to the edit information page >>> The **customer** edits the desired information >>> System checks for any data outside tolerances >>> The **customer** presses the save button and the information is updated.

---
### Elements Needed
1. Data fields for customer information is shown
2. Customer has the ability to add new contacts, such as new contact name and phone number, all other items like billing information, address and so forth are displayed but the Customer is not able to edit them without first requesting Admin (over phone) to change these items. Also note, the new contact/phone number will still need to be approved by the Admin
3. Save button that verifies if all data is correct, verifies all required data has been entered.

---
### Layout of Elements
Client very keen on keeping design the same as current application, meaning address/phone-number/all contacts are displayed on the first tab (call it "general tab"), second tab displays more information regarding customer such billing and so on

---
### Business Rules 
A way to monitor all history on each customer is preferred, this way all changes to a user is visible or can be used to monitor accounts by Admin

All new information that is provided needs to match the format of that information.

---
### Questions / Answers
1. Similar Question to vendor page is regarding whether or not to change up the design or keep the style similar to their current system?
  1. Answer
