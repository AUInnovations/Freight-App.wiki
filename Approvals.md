######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/Approvals#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/Approvals#main-flow)
3. [Alternate Flows](https://github.com/AUInnovations/Freight-App/wiki/Approvals#alternate-flows)
4. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/Approvals#elements-needed)
5. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/Approvals#layout-of-elements)
6. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/Approvals#business-rules)
7. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/Approvals#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/6)
Any changes to **Customer** or **Vendor** information that requires validation will be placed in a separate database awaiting approval by a **Broker**.  Once the changes are made and awaiting approval, **Brokers** will be notified that there are changes that need to be approved.  If the changes directly affect an open order the **Broker** will make contact with the affected parties to ensure there are no mistakes in the delivery.

---
### Main Flow
Describe the main flow using arrows such as, bolding actors in the flow:

**User** double click on order in grid >>> **System** loads the order displaying the various editable information >>> **User** edits information >>> **System** enables save button once it detects changes >>> **User** clicks save >>> **System** saves order and returns User to previous page for order selection. 

---
### Alternate Flows
Same as above but for alternate flows.

---
### Elements Needed
For Example, need a grid displaying such and such in the columns.  Need button that when pressed does so and so.

---
### Layout of Elements 
If specified explicitly, for example they want the logout button in the top right or whatever, otherwise the UI design is up to the developers.  If no specifications, still include the title but leave this category blank.

---
### Business Rules 
For example, Date range selector should not exceed today's date.  So and so button should not be clickable until so and so option is selected.

---
### Questions / Answers
1. **This is a question and it will be bold**
  1. This is an answer and it will not be bold.  This section will usually not be filled out in the initial write up.
2. **When a developer has a question while developing, they can post a question in the wiki page related to the use case**
  1. And then add the "question" label to the related GitHub issue.  Before a talk/email/meeting/call with the client, we'll be able to sort and pull all those questions to get them all answered.

---
