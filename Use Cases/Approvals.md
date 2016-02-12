#Approvals

######Table of Contents
1. [Goal](https://github.com/AUInnovations/Freight-App/wiki/Approvals#goal)
2. [Main Flow](https://github.com/AUInnovations/Freight-App/wiki/Approvals#main-flow)
3. [Alternate Flows](https://github.com/AUInnovations/Freight-App/wiki/Approvals#alternate-flows)
4. [Elements Needed](https://github.com/AUInnovations/Freight-App/wiki/Approvals#elements-needed)
5. [Layout of Elements](https://github.com/AUInnovations/Freight-App/wiki/Approvals#layout-of-elements)
6. [Business Rules](https://github.com/AUInnovations/Freight-App/wiki/Approvals#business-rules)
7. [Questions / Answers](https://github.com/AUInnovations/Freight-App/wiki/Approvals#questions--answers)


### Goal - [Ticket Link](https://github.com/AUInnovations/Freight-App/issues/39)
Any changes to **Customer** or **Vendor** information that requires validation will be placed in a separate database awaiting approval by a **Broker**.  Once the changes are made and awaiting approval, **Brokers** will be notified that there are changes that need to be approved.  If the changes directly affect an open order the **Broker** will make contact with the affected parties to ensure there are no mistakes in the delivery.

---
### Main Flow
User selects edit information option >>> Current input fields become editable >>> User changes information >>> User selects Submit for Approval >>> Validates all required information is present and valid >>> Changes are sent to approval database >>> **Broker** reviews information.

---
### Alternate Flows


---
### Elements Needed
Input fields for the information that requires being changed.  Approval Button.

---
### Layout of Elements 
Depending on what information needs to be changed, the appropriate form will be displayed with the current information.
At the bottom of the page will be a submit for approval button.

---
### Business Rules 
All original validation will apply for any changes being made as well.

---
### Questions / Answers
1. **This is a question and it will be bold**
  1. This is an answer and it will not be bold.  This section will usually not be filled out in the initial write up.
2. **When a developer has a question while developing, they can post a question in the wiki page related to the use case**
  1. And then add the "question" label to the related GitHub issue.  Before a talk/email/meeting/call with the client, we'll be able to sort and pull all those questions to get them all answered.

---
