Today I was spending time on cloudformation scripts and I had everything set up 'right'. 

I was spinning up 2 instances, each in different AZ's behind the ELB, and through Security Groups, they could only be hit on port 80 from the ELB and remotely accessed through a NAT instance. Port 80 was up and I was able to remotely access them via NAT. 

However the TCP:80 health check was showing both instances out of service. I tripled checked the Security Groups, and everything was as it should be.</br> 
After reading AWS docs, I realized the actual AMI's I was using were not the proper AMI's. I got them from the AWS Community, not AWS Marketplace. That was the problem. AWS ELB's only support AMI's that they maintain. 


Reference: http://aws.amazon.com/ec2/faqs/#elastic-load-balancing

Q: Can I load balance Amazon EC2 instances launched using a Paid AMI?

You can load balance Amazon EC2 instances launched using paid a AMI from AWS Marketplace. However, Elastic Load Balancing does not support instances launched using a paid AMI from Amazon DevPay site. 
