## Send email notification if particular instance is stopped 

Services we will use in this scenario is SNS, Cloud Watch, Ec2 and obviously Lamda Function 🤣

### Follow below steps to achieve the above mentioned scenario 

1. Create a Ec2 instance

![ec2-stop1](https://user-images.githubusercontent.com/29688323/92252890-7cb2b300-eeec-11ea-819c-e8e0e9b64cd2.PNG)

2. Create SNS topic 

Navigate to SNS ( Simple Notification Service ) in AWS account --> Click on Topic --> Click on Create topic

![ec2-stop3](https://user-images.githubusercontent.com/29688323/92253905-c059ec80-eeed-11ea-85ae-248df7eb4385.PNG)

Give meaningful name, Display name and click on Create Topic

![ec2-stop2](https://user-images.githubusercontent.com/29688323/92254531-a967ca00-eeee-11ea-9162-e0fd183a7387.PNG) 

Scroll down and click on create subscription 

![ec2-stop4](https://user-images.githubusercontent.com/29688323/92254238-39594400-eeee-11ea-9774-d0880621f3d7.PNG)

Select Protocol as Email, enter proper email id and click on Create Subscription 

![ec2-stop5](https://user-images.githubusercontent.com/29688323/92254890-314dd400-eeef-11ea-90e5-5cc52819e576.PNG)

After creating Subscription, from AWS you will receive a notification to confirm subscription as shown in below picture ( That's the reason double check the entered mail id while creating subscription is correct)

![ec2-stop6](https://user-images.githubusercontent.com/29688323/92255649-424b1500-eef0-11ea-84be-501c2747222b.PNG)

Once you click on Confirm Subscription, you will redirected to Subscription Confirmed! window as shown below 

![ec2-stop7](https://user-images.githubusercontent.com/29688323/92256126-ef259200-eef0-11ea-81a1-8c0cf77fe2f3.PNG)

Then Navigate to Subscriptions page if you have Subscribed properly then you will see status as Confirmed as shown below 

![ec2-stop8](https://user-images.githubusercontent.com/29688323/92256328-3744b480-eef1-11ea-8d3c-c18ce98c2ef9.PNG)

3. Create IAM policy and IAM role

Navigate to IAM --> click on policies --> click on create policy 

![ec2-stop9](https://user-images.githubusercontent.com/29688323/92260216-301fa580-eef5-11ea-8343-9dc7849260ce.PNG)

Select SNS and CloudWatch Logs full access, Review policy, give meaningful name and click on create policy 

![ec2-stop11](https://user-images.githubusercontent.com/29688323/92261017-6a3d7700-eef6-11ea-8161-81e4b5f9d4e0.PNG)

 