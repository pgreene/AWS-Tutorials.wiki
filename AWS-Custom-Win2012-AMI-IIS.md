## Requirements
<ol>
<li> <b>BEFORE turning your instance into a custom AMI</b>
that can be used to launch new instances, you need to (in the original instance) run the Ec2ConfigService Settings tool (found in the start menu when remoted into the original instance using RDP), and enable the option to generate a new password on next reboot. Save this setting change.<br/>

Then when you do create an AMI from the original instance, and use that AMI to launch new instances, they will each boot up to your custom Windows image but will choose their own random administrator password.<br/>

At this point you can go to your ec2 dashboard and retrieve the newly-generated password for the new instance based on the old AMI, and you'll also be able to download the RDP file used to connect to it. </li>
<li> Start with an EBS Windows Backed AMI </li>
</ol>

## Initial Launch Steps

1. Log into your AWS management console
1. Launch new instance ![Launch](AWS-launch-01.png)
1. Choose Microsoft Windows Server 2012 Base AMI ![AMI](AWS-Base-02.png) 
1. Choose Instance Type, ensuring it's an EBS backed volume ![EBS](AWS-EBSBacked-03.png)
1. Select the subnet you wish your new custom AMI to be in.
1. Click NEXT Add Storage and add another EBS SSD volume with 80 Gigs. Ensure Delete on Termination is not selected. ![Storage](AWS-AddStorage-04.png)
1. Tag instance with the name you prefer, in this case: web-dev
1. Next configure Security Group (or add an existing one) with ports: 80,443,8172,7443 & 3389 open & ensure the default VPC Security Group is added
1. Review & Launch choosing existing key pair; m-dev

## Config

1. RDP into the new AMI, and install windows updates
1. Create directories needed for IIS sites and apps via cmd.exe
```bash
mkdir d:\methoddata\
mkdir d:\methoddata\api
mkdir d:\methoddata\apps
mkdir d:\methoddata\authservice
mkdir d:\methoddata\methodintegration
mkdir d:\methoddata\signin
mkdir d:\methoddata\signup
mkdir d:\iislogs
```
1. Join machine to the domain, METHOD.local with platformuseryyz
1. Use Server Manager and install IIS (Web Server), along with .NET Framework 3.5 and 4.5 (with HTTP Activation Features) & for Role Services; HTTP Redirection and WebDAV Publishing, URL Authorization, Windows Authentication, IIS Management Scripts and Tools

## References
* http://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/Creating_EBSbacked_WinAMI.html