## Requirements
<ol>
<li> <b>BEFORE turning your instance into a custom AMI</b>
that can be used to launch new instances, you need to (in the original instance) run the Ec2ConfigService Settings tool (found in the start menu when remoted into the original instance using RDP), and enable the option to generate a new password on next reboot. Save this setting change.<br/>

Then when you do create an AMI from the original instance, and use that AMI to launch new instances, they will each boot up to your custom Windows image but will choose their own random administrator password.<br/>

At this point you can go to your ec2 dashboard and retrieve the newly-generated password for the new instance based on the old AMI, and you'll also be able to download the RDP file used to connect to it. </li>
<li> Start with an EBS Windows Backed AMI </li>
</ol>

## Steps
<ol>
<li>Log into your AWS management console</li>
<li>Launch new instance ![Launch](AWS-launch-01.png) </li>
<li>Choose Microsoft Windows Server 2012 Base AMI ![AMI](AWS-Base-02.png) </li>
<li>Choose Instance Type, ensuring it's an EBS backed volume AWS-EBSBacked-03.png </li>
<li>Select the subnet you wish your new custom AMI to be in</li>
<li>Click NEXT Add Storage and add another EBS SSD volume with 80 Gigs. Ensure Delete on Termination is not selected. ![Storage](AWS-AddStorage-04.png) </li>
<li>Tag instance with the name you prefer, in this case: web-dev</li>
<li>Next configure Security Group (or add an existing one) with ports: 80,443,8172,7443 & 3389 open</li>
<li>Review & Launch choosing existing key pair; m-dev</li>
<li></li>
</ol>

## References
* http://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/Creating_EBSbacked_WinAMI.html