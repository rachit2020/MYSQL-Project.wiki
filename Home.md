Welcome to the MYSQL-Project wiki!
> Retail Depart in Bank accepts the application for new account opening and sends it to
the backend operations team to process. There are three steps involved in processing
the application. Each step is processed by an Agent.
Step1: Maker: He is doing the data entry job, enter the information into the system.
Step 2: Checker: He validates the data entered by Maker, and can accept or reject it.
If It is rejected, then it is sent back to Maker and it is reverified else if it’s
successful it is sent to Approver.
Step3: Approver: He approves the application and account is
created. Below are the two tables


***
Table1: Agent Data: where agent details are stored
Agent Table
Agent_Id Name
1 Vijay
2 Rajesh
3 Satish
4 Anji


***
Table2: Case_transaction_details: Each step in the Backend operation is stored.
Case_transaction_details
Case_Id Stage Login_Time Logout_time Agent_id Status
101 Maker 5/11/2019 10:20 10:30 2 Success
102 Maker 10:25 10:35 1 Success
103 Maker 10:40 10:50 2 Success
101 Checker 10:45 11:00 3 Success
101 Approver 11:15 11:30 2 Success
102 Checker 10:50 11:00 1 Reject
102 Maker 11:15 11:45 4 Reverify
103 Checker 11:30 11:40 2 Reject

***
Please Write SQL queries for below,
1.How many unique cases per day?
2.Case Id which is rejected by checker but still not reverified?
3.Top Agent names with who processed more applications?
