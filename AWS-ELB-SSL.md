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
