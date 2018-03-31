## Test Case #1
**Test Case ID:** 1  
**Test Case Name:** Giving freelancer feedback     
**Description:** Testing client giving freelancer feedback after project completion   
**Related Requirements:** 1.1.4.1.1  
**Designed by:** Baran Kılıç  
**Designed date:** 1/4/2018  
**Execution by:** -  
**Execution date:** -
  
**Preconditions:**  
1. The user is logged in.
1. The user has created a project.
1. The user has selected a bidder for the project.
1. The freelancer has completed the project.
1. The user is on project page.

| Step | Action | Test Data | Expected Result | Actual Result | Pass/Fail | Comment |
| ----- |-------| ----- | --- | --- | --- | --- |
| 1 | User clicks "Give feedback" button |  | Feedback page with rating stars and comment box is shown |  |  | |
| 2 | User rates the freelancer for process category | processRate = 4 | 4 star is shown next to the process text |  |  | |
| 3 | User rates the freelancer for product category | productRate = 5 | 5 star is shown next to the product text |  |  | |
| 4 | User enters comment | commentText= "Hired again, and would hire again. Very satisfied with his work, professional, communication great, responsive. Excellent to work with. Pleasure to do business with." |  |  |  | |
| 5 | User clicks "Submit feedback" button |  | Project page is shown |  |  | |
| 6 | Check postcondition 1 |  |  |  |  | |

**Postconditions:**  
1. The feedback with processRate = 4 , productRate = 5 and commentText= "Hired again, and would hire again. Very satisfied with his work, professional, communication great, responsive. Excellent to work with. Pleasure to do business with." values for freelancer is saved in the database.

## Test Case #2
**Test Case ID:** 2  
**Test Case Name:** Giving client feedback     
**Description:** Testing freelancer giving client feedback  
**Related Requirements:** 1.1.4.1.2  
**Designed by:** Baran Kılıç  
**Designed date:** 1/4/2018  
**Execution by:** -  
**Execution date:** -
  
**Preconditions:**  
1. The user is logged in.
1. The user has bid for a project.
1. The user has completed the project.
1. The user is on project page.

| Step | Action | Test Data | Expected Result | Actual Result | Pass/Fail | Comment |
| ----- |-------| ----- | --- | --- | --- | --- |
| 1 | User clicks "Give feedback" button |  | Feedback page with rating stars and comment box is shown |  |  | |
| 2 | User rates the client for payment category | paymentRate = 5 | 5 star is shown next to the payment text |  |  | |
| 3 | User clicks "Submit feedback" button |  | The system shows an error message indicating that rating every category is mandatory and the not rated categories are emphasized with red borders |  |  | |
| 4 | User rates the client for communication category | communicationRate = 2 | 2 star is shown next to the communication text |  |  | |
| 5 | User rates the client for project description category | projDescRate = 3 | 3 star is shown next to the project description text |  |  | |
| 6 | User leaves the text box for comment empty |  |  |  |  | |
| 7 | User clicks "Submit feedback" button |  | Project page is shown |  |  | |
| 8 | Check postcondition 1 |  |  |  |  | |

**Postconditions:**  
1. The feedback with paymentRate = 5 , communicationRate = 2, projDescRate = 3 and commentText= "" values for client is saved in the database.


## Test Case Template
**Test Case ID:**  
**Test Case Name:**    
**Description:**    
**Related Requirements:**    
**Designed by:**  
**Designed date:**   
**Execution by:**   
**Execution date:**
  
**Preconditions:**  
1. abc
1. abc

| Step | Action | Test Data | Expected Result | Actual Result | Pass/Fail | Comment |
| ----- |-------| ----- | --- | --- | --- | --- |
| 1 |  |  |  |  |  | |
| 2 |  |  |  |  |  | |
| 3 |  |  |  |  |  | |

**Postconditions:**  
1. abc
1. abc
