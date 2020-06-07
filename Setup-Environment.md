## Setup Simple Email Service
Go to Simple Email Service and select Manage Identity
![Manage Identity](https://github.com/donniebryson/LambdaPlay1/blob/master/manage_identity.JPG)
First we must verify a domain for SES. 
![Domain Verify](https://github.com/donniebryson/LambdaPlay1/blob/master/verify_domain.JPG)
Next verify email addresses. This is completed as a emailed link that is clicked. It verifies that someone has access to the email address. 
![Verify Email](https://github.com/donniebryson/LambdaPlay1/blob/master/verify_email.JPG)
## Setup lambda function
Add the lambda function as displayed below.
![Setup Lambda](https://github.com/donniebryson/LambdaPlay1/blob/master/setup_function.JPG)
Click CloudWatch Events/EventBridge and setup the timer trigger as below. I named mine GospelMailboxTimer but you can name it whatever you like. 
![Timer Trigger](https://github.com/donniebryson/LambdaPlay1/blob/master/use_timer_trigger.JPG)




