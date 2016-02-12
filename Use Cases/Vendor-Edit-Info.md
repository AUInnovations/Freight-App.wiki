# Vendor Edit Info

######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#main-flow)
3. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#elements-needed)
4. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#layout-of-elements)
5. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#business-rules)
6. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/Vendor-Edit-Info#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/11)
The section allows for **Vendors** to view their current information and edit it.  

---
### Main Flow
1. The **Vendor** navigates to the edit information page >>> The **Vendor** edits the desired information >>> System checks for any data outside tolerances >>> The **Vendor** presses the save button and the information is updated.

---
### Elements Needed
1. Data fields for vendor information is displayed
2. Vendor has only the ability to add new Driver Names and Phone numbers, all other fields are shown but not editable (leading to the Vendor having to request, over phone, the chance to edit other information). Also note, the new contact/phone number will still need to be approved by the Admin
3. Save button that verifies if all data is correct, verifies all required data has been entered

---
### Layout of Elements 
From current client application, editable buttons are placed on top right side

---
### Business Rules 
A way to monitor all history on each vendor is preferred, this way all changes to a user is visible or be used to monitor accounts and so forth 

All new information that is provided needs to match the format of that information.  Submit button will verify if all required data has been filled out.

---
### Questions / Answers
1. Should we keep the layout the same as their current application?
  1. Answer
