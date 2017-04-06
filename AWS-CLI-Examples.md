Here are some practical examples for AWS CLI
## Route 53
List all your hosted zones from Route 53.. but just the actual URLs and nothing else;

    aws route53 list-hosted-zones-by-name | grep -i Name | awk '{ $1=""; print }' | sed 's/"//g' |  sed 's/.com./.com/g'

Explained: 
* `grep -i Name` filters just the hosted zone names
* `awk '{ =""; print }'` Takes away the indentation from the outputted list
* `sed 's/"//g'` Takes away the quotations
* `sed 's/.com./.com/g'` takes away the last period in the URLs
