Here are some practical examples for AWS CLI
## Route 53
List all your hosted zones (domains) from Route 53.. but just the actual URLs and nothing else;

    aws route53 list-hosted-zones-by-name | grep -i Name | awk '{ $1=""; print }' | sed 's/"//g' |  sed 's/.com./.com/g'

    aws route53 list-hosted-zones-by-name | grep -i Name | awk '{ $1=""; print }' | sed 's/"//g' | sed 's/.com./.com/g' | sed 's/.org./.org/g' | sed 's/.ca./.ca/g' | sed 's/.net./.net/g' | sed 's/.uk./.uk/g' #Clean urls with .com, .ca, .net, .uk

Explained: 
* `grep -i Name` filters just the hosted zone names
* `awk '{ $1=""; print }'` Takes away the indentation from the outputted list
* `sed 's/"//g'` Takes away the quotations
* `sed 's/.com./.com/g'` takes away the last period in the URLs

List all record sets (subdomains) from 1 hosted zone 

    aws route53 list-resource-record-sets --hosted-zone-id BLAHBLAHXYZ | grep Name | grep -v DNS | sed 's/"//g' | awk '{ $1=""; print }' | sed 's/.com.,/.com/g' | sed 's/.com./.com/g'

Explained: 
* `grep Name` filters just the subdomain names and the actual AWS DNS Names
* `grep -v DNS` excludes the AWS DNS Names
* `sed 's/"//g'` Takes away the quotations
* `sed 's/.com./.com/g'` takes away the last period in the URLs
* `awk '{ $1=""; print }'` Takes away the indentation from the outputted list
* `sed 's/.com.,/.com/g'` takes away the last period and commas in the URLs
* `sed 's/.com./.com/g'` takes away the last period in the URLs

