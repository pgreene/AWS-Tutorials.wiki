Have you ever run into the issue where you have a Cloudformation Template that works fine in US-EAST-1 region, but once you run it in another region the Launch Configuration, AWS::CloudFormation::Init"
doesn't seem to behave the same?

Symptoms:
* 301 redirects in the cloud init logs when accessing S3 Buckets that are in the proper region (same region you are deploying to)
* Files downloaded from S3 seem corrupted, don't execute properly or seem to be missing data
* you run the same template in us-east-1 region and it works (using us-east-1 S3 buckets)

The source of the problem is the S3 URL you are providing in your cloudformation template. 
You need to use a region specific endpoint, for example if you're deploying to us-west-1;

https://s3-us-west-1.amazonaws.com

instead of

https://s3.amazonaws.com

```json
"c:\\config\\file.zip": {
"source": {"Fn::Join": ["", ["https://s3-us-west-1.amazonaws.com/bucketname/file.zip"]]},
"authentication": "S3AccessCreds"
}
```

For legacy reasons the default Amazon S3 region in most/all AWS SDKs is US Standard, which automatically routes requests to facilities in Northern Virginia or the Pacific Northwest using network maps. This is why you need to ensure your endpoint is correct. Cloudformation doesn't throw an error either.