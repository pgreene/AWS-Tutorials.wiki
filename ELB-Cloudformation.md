# Enable Sticky Sessions
```json
    "ELB" : {
      "Type" : "AWS::ElasticLoadBalancing::LoadBalancer",
      "Properties" : {
        "CrossZone" : "true",
        "SecurityGroups" : [ { "Ref" : "ELBSG" } ],
        "LBCookieStickinessPolicy" : [{
   			"PolicyName" : "CookieBasedPolicy"
			}],
        "Subnets" : { "Ref" : "Subnets" },
        "Listeners" : [ 
        	{ "LoadBalancerPort" : "80", "InstancePort" : "80", "Protocol" : "HTTP", "PolicyNames" : ["CookieBasedPolicy"] }  
        	],
        "HealthCheck" : { "Target" : "HTTP:80/iisstart.htm", "HealthyThreshold" : "2", "UnhealthyThreshold" : "3", "Interval" : "30", "Timeout" : "20" }
      }
    },

    "ELBSG" : {
      "Type" : "AWS::EC2::SecurityGroup",
      "Properties" : {
        "GroupDescription" : "Enable HTTP access",
        "VpcId" : { "Ref" : "VpcId" },
        "SecurityGroupIngress" : [ 
         {"IpProtocol": "tcp", "FromPort": "80", "ToPort": "80", "CidrIp": "0.0.0.0/0"},
         {"IpProtocol": "tcp", "FromPort": "443", "ToPort": "443", "CidrIp": "0.0.0.0/0"}
         ],
        "SecurityGroupEgress" : [ 
        {"IpProtocol" : "tcp", "FromPort" : "80", "ToPort" : "80", "CidrIp" : "0.0.0.0/0"}, 
        {"IpProtocol" : "tcp", "FromPort" : "443", "ToPort" : "443", "CidrIp" : "0.0.0.0/0"}
        ]
      }
    },
```
