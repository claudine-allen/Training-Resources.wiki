# Introduction
This page contains a collection of simple yet interesting case studies which I use within training courses especially when teaching modelling using UML. Have fun trying some of them out for creating programming or modelling projects for yourself.

# Case Study 1 - MDC Online Account Application
## Background
MDC bank is doing everything possible to reduce the client wait time within their branches. Their strategy includes among other things, increasing the number of services which can be accessed on-line or at automatic teller machines. They have therefore been investing heavily in online banking strategies. Recently they have decided that they want to develop a web application for opening new accounts. 
##Background

## Initial Requirements
We need our clients to be able to apply online for any of the accounts we have available. These accounts include:
* Savings Account- There are currently three kinds of saving accounts, Senior Citizens, Young Savers and Regular Savings. At different times the bank introduces new types. Different kinds of savings accounts vary by minimum balance, transaction charges, interest rate, number of account holders and age restrictions. 
* Checking Account - There are two types of checking accounts, Business Checking and Personal Checking. These vary by virtue of interest rates paid, overdraft allowances and interest on those overdrafts, minimum balance and the charges associated with going below the minimum balance.
* Loan Account - there are several different classes of loan accounts. These include motor vehicle, house repairs, debt consolidation, education, undisclosed consumption, business loan. There are variations again terms of interest rates on the loans. 
* Credit Card - We offer three types of credit cards. Silver, Gold and Platinum. The different cards are accessed based on earning levels. Each card is assigned a limit that is 100 percent higher than the applicant’s gross monthly income. This can be adjusted downward by the client later or by the bank during the review process based on the applicant’s current expenses and debt service ratio.

* We expect that the system will allow the applicant to: 
    1. Create an online account for the application process if they do not already have an MDC Online account. 
    2. Once they are registered. They should be able to apply for the account of interest to them, providing the necessary information and copy of the relevant documents. 
    3. The system should advise the applicant clearly whether their application is complete or not and if incomplete which document(s) need to be added or what part of the application is incomplete. The system should allow the user to save an incomplete application and return to it later. 
    4. Once the user completes the online application process. A customer service agent is assigned by the system to deal with the application. 
    5. The customer is notified to submit the documents in an envelope using the special drop box at the branch they indicated on the application. 
    6. The customer service agent verifies the documents. If the documents are incomplete or do not match those placed on line or is in any other way invalid the application is rejected with explanation. If the documents are verified then the customer service agent has to process the application and open the account, if it is a savings or checking account. If the account is a credit card or loan account application, the application is handed over to a loans officer who has the job of approving the loan based on the relevant debt-service ratios and credit checks as required by the bank’s policies. The application may be approved and the loan or credit card granted or the loan or credit card application may be rejected. Either way, this information is recorded in the system by a change of the application’s status. The system also sends and email notification to the customer. An application must always have a status to indicate to the user the progress of his application. Possible values for the status of an application are INCOMPLETE, COMPLETE, BEING PROCESSED, PROCESSEDAPPROVED, PRO- CESSEDREJECTED.

It is important that the web application clearly displays the features of each account at the beginning of the application process when they select the account. It is also important that all policies and legal requirements regarding disclosure etc. be displayed to the user when they try to submit an application and they should should be asked to agree or disagree with these agreements. When the application is complete and approved. The client will need to come in and affix their signature electronically to the online application.

# Case Study 2 - UEI Social Media Platform
## Background
The Guild of undergraduates of The University of The East Indies (UEI) and the UEI Alumni Association wants to create a social media platform strictly for students of The UEI as a method of collaboration and socialization for current and past students. A task force has been set up to collaborate with your software company to guide the development process. 
## Initial Requirements
A list of initial user requirements have been described by The UEI social media Task force as follows: 
* The system shall allow the only registered UEI students or graduates of the UEI to register as users 
* A registered user will be able to search for other registered users 
* A registered user shall be able to send a friend request to another registered user 
* A registered user shall be able to accept or deny a friend request that has been sent to him/her (accepted friend request makes the two persons friends of each other) 
* Each registered user shall have a personal page on which they can post text messages, multimedia messages, videos, audio or images 
* Users shall receive notifications of all posts and interactions on their friends’ pages 
* Registered Users shall be able to provide a reaction to posts on the pages of their friends – LOVE, LIKE or DISLIKE) 
* Registered users shall be able to provide a comment to posts on the page of their friends 
* Registered Users shall be able to share a post from a friend’s page to their page 
* The system shall allow live text-based chat sessions between users who are friends of each other. 


# Case Study 3 - BIZCONXNS
## Background
An organization named Bizconxns currently connects service providers such as plumbers, electricians, tilers, and masons with persons in need of their services. Bizconxns requires a web-based application to facilitate the provision of this service. Below are the main functionality highlighted as simple use case descriptions by an analyst who had a brief meeting with their owner and CEO.
## Initial Requirements

* Register as provider - allows a website visitor to register as a user by supplying personal data, information on service(s) provided and banking information 
* Register as customer - allows a website visitor to register as a customer by supplying personal data and payment information 
* Search services - Allows a customer to search for a service provider by providing search criteria 
* Request Service - Allows a customer to request a service from a selected provider 
* Accept Request - Allows a provider to accept a request resulting in the creation of a job with a status of new. 
* Change Job Status manually:
    * Allows a job’s status to be changed - A provider may change a job’s status to in progress from new once the deposit has been made.
    * When a provider is finished doing the service, he/she will mark the job as completed 
* Rate Provider - Allows a customer to provide a rating for a provider 
* Make Payment - Allows a customer to make final payment for a completed job, automatically changing its status to closed 
* Update Customer Profile - Allows a customer to update their profile including their personal data
* Update Provider Profile - Allows a provider to update their profile including their personal data 
* View transaction history - Allows a customer to view the details of past payments with any of the providers for a period 
* View Payments - Allows a provider to view payments received over a specified period. 





