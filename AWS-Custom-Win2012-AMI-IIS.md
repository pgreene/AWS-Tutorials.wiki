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

* RDP into the new AMI, and install windows updates
* Run ```c:\Windows\Microsoft.NET\Framework\v4.0.30319\aspnet_regiis.exe -ir``` via cmd.exe
* Create directories needed for IIS sites and apps via cmd.exe
```bash
mkdir d:\methoddata\
mkdir d:\methoddata\api
mkdir d:\methoddata\apps
mkdir d:\methoddata\authservice
mkdir d:\methoddata\methodintegration
mkdir d:\methoddata\signin
mkdir d:\methoddata\signup
mkdir d:\iislogs
mkdir d:\iislogs\api
mkdir d:\iislogs\apps
mkdir d:\iislogs\authservice
mkdir d:\iislogs\methodintegration
mkdir d:\iislogs\signin
mkdir d:\iislogs\signup
```
* Join machine to the domain, METHOD.local with platformuseryyz
* Use Server Manager and install IIS (Web Server), along with .NET Framework 3.5 and 4.5 (with HTTP Activation Features) & for Role Services; HTTP Redirection and WebDAV Publishing, URL Authorization, Windows Authentication, IIS Management Scripts and Tools.

## IIS Config
* Open up the IIS Manager, and initially you'll be asked if you want to get started with MS Web Platform, click yes. You'll have to enable file downloads in IE Internet Options under the Security Tab.
* Install Web Deploy 3.5

### Create Self Signed Cert
* In IIS Manager, click on the Server Certificates Feature
* In the Actions pane, click Create Self-Signed Certificate
* On the Create Self-Signed Certificate page, type a friendly name for the certificate in the Specify a friendly name; ```*.methodcrm.com``` for the certificate box and select Web Hosting for the certificate store, and then click OK


### Create Sites
* In IIS Manager, go to the Default Site Bindings and delete all of them excluding the port 80 binding, and change that to port 8080
* Now create the sites needed;
    * (1st) site name will be the domain name of the sales site, in this case we're using methodcrm.com which will point to ```d:\methoddata\methodintegration\``` using ```method\platformuseryyz``` domain user to connect. An application pool will be created with the new site, leave it as it is with the same name.
    * (for Win2008 Server you would have to do this to edit your binding accordingly: open the cmd.exe prompt and update the binding; ```%windir%\system32\inetsrv\appcmd set site /site.name:"methodcrm.com" /+bindings.[protocol='https',bindingInformation='*:443:methodcrm.com']``` however with win2012 you can just use the UI in IIS Manager
    * (2nd) site name will be; ```services``` and the physical path: ```d:\methoddata\methodintegration\``` & Site Bindings will be: ```http services.methodcrm.com 80``` and ```https services.methodcrm.com 7443```
using the self signed cert created in above steps
    * (2nd) site will have 2 apps created under it: **(A)** ```authservice``` using physical path; ```d:\methoddata\authservice``` , connecting as ```method\platformuseryyz``` and **(B)** ```mapi``` using physical path; ```d:\methoddata\api``` , connecting as ```method\platformuseryyz```
    * (3rd) site name will be; ```signin``` and the physical path: ```d:\methoddata\signin\``` & Site Bindings will be: ```https signin.methodcrm.com 443```
    * (4th) site name will be; ```signup``` and the physical path: ```d:\methoddata\signup\``` & Site Bindings will be: ```https signup.methodcrm.com 443```

### IIS Log Config
Logs rapidly growing and expanding can take a server down. Scheduling role over via max file sizes is a great way to help mitigate this.
* for each site in IIS, configure the logs accordingly;
    * Directory; ```d:\iislogs\<respective folder>
    * Log File Role Over; ```Max File Size (in bytes): 268435456``` (which is 256 MB)
    * Use local time for file naming and rollover ```(yes)```

![Logging](AWS-logs.png)

![Logging](AWS-logs2.png)

## References
* http://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/Creating_EBSbacked_WinAMI.html