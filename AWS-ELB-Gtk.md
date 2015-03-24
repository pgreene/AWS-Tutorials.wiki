# AWS ELB Multi AZ
Today I was spending time on cloudformation scripts and I had everything set up 'right'. </br>
I was spinning up 2 instances, each in different AZ's behind the ELB, and through Security Groups, they could only be hit on port 80 from the ELB and remotely accessed through a NAT instance. Port 80 was up and I was able to remotely access them via NAT. However the TCP:80 health check was showing both instances out of service. I tripled checked the Security Groups, and everything was as it should be.</br> 
After reading AWS docs, I realized the actual AMI's I was using were not the proper AMI's. I got them from the AWS Community, not AWS Marketplace. That was the problem. AWS ELB's only support AMI's that they maintain. </br>
Reference: http://aws.amazon.com/ec2/faqs/#elastic-load-balancing

Q: Which operating systems does Elastic Load Balancing support?
Elastic Load Balancing supports Amazon EC2 instances with any operating system currently supported by the Amazon EC2 service.

I'm sure there's a way I could configure the community AMI to work behind the ELB, but I rather have that working out of the gate.

# AWS ELB SSL
How to generate and add proper cert in AWS ELB from godaddy
## High Level
*IMPORTANT - KEYS and CERTS have to be in proper RSA format for AWS ELB*

1. combine self signed cert with go daddy's cert (the numbered one) into one PEM file on the server
1. in the ELB, add RSA private key we generated, after converting it to RSA format for AWS ELB
1. in the ELB, add the combined self signed cert with go daddy's cert (the numbered one) in proper format
1. add certificate chain in AWS ELB (in proper format) - which was go daddy's bundled crt file

## Low Level
```bash
# Ensure its RSA for AWS ELB
cd /etc/ssl/
openssl req -nodes -newkey rsa:2048 -keyout sub.domain.com.key -out sub.domain.com.csr

# Add your generated CSR to godaddy account
# http://support.godaddy.com/help/article/4976/rekeying-an-ssl-certificate

# Copy your GoDaddy zip file (premium or standard cert) onto your instance in /etc/ssl and unzip it
unzip 42e7dbb616373.zip

# Create .PEM file that contains intermediate cert and instance cert
cat sub.domain.com.csr > sub.domain.com.pem
cat 42e7dbb616373.crt >> sub.domain.com.pem

# Convert private key & pem to format AWS ELB is expecting
openssl rsa -in sub.domain.com.key -text # copy into private key text field of ELB
openssl x509 -inform PEM -in sub.domain.com.pem # copy into public cert text field of ELB
openssl x509 -inform PEM -in gd_bundle-g2-g1.crt # copy into chain cert text field of ELB
```
Or you can upload via CLI to IAM

# AWS ELB SSL SELF SIGNED CERT
```bash
sudo -i 
cd /etc/ssl/
openssl req -new > new.ssl.csr
openssl rsa -in privkey.pem -out new.cert.key
openssl x509 -in new.ssl.csr -out new.cert.cert -req -signkey new.cert.key -days 3650
cp new.cert.cert server.crt
cp new.cert.key server.key

cat new.ssl.csr > server.pem
cat server.crt >> server.pem
openssl rsa -in new.cert.key -text # copy into private key text field of ELB
openssl x509 -inform PEM -in server.pem # copy into public cert text field of ELB
openssl x509 -inform PEM -in server.crt # copy into chain cert text field of ELB
```