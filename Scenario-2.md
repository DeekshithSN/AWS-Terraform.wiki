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


 