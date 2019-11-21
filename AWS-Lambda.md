{{Advert|date=October 2018}}
{{Infobox software
| name = AWS Lambda
| developer = [[Amazon.com]]
| released = {{Release date and age|2014|11}}
| operating system = [[Cross-platform]]
| language = English
}}

'''AWS Lambda''' is an [[event-driven programming|event-driven]], [[serverless computing]] platform provided by [[Amazon.com|Amazon]] as a part of the [[Amazon Web Services]]. It is a computing service that runs code in response to [[Event (computing)|events]] and automatically manages the computing resources required by that code. It was introduced in November 2014.<ref>{{Cite web|url=http://sdtimes.com/amazon-introduces-lambda-containers/|title=Amazon introduces Lambda, Containers at AWS re:Invent - SD Times|date=2014-11-14|website=SD Times|language=en-US|access-date=2016-06-09}}</ref> 

The purpose of Lambda, as compared to [[Amazon Elastic Compute Cloud|AWS EC2]], is to simplify building smaller, on-demand applications that are responsive to events and new information. AWS targets starting a Lambda instance within milliseconds of an event. [[Node.js]], [[Python (programming language)|Python]], [[Java (programming language)|Java]], [[Go (programming language)|Go]]<ref>https://aws.amazon.com/blogs/compute/announcing-go-support-for-aws-lambda/</ref>, [[Ruby (programming language)|Ruby]]<ref>https://aws.amazon.com/blogs/compute/announcing-ruby-support-for-aws-lambda/</ref> and [[C Sharp (programming language)|C#]] through .NET Core are all officially supported {{asof|2018|lc=1}}, and other languages can be supported via call-outs.

AWS Lambda supports securely running [[native code|native]] [[Linux]] [[executable]]s via calling out from a supported runtime such as Node.js.<ref name="">{{cite web|url=https://aws.amazon.com/blogs/compute/running-executables-in-aws-lambda/|title=Running Arbitrary Executables in AWS Lambda|website=AWS Compute Blog|date=15 April 2015|accessdate=16 July 2016|last=Wagner|first=Tim}}</ref> For example, [[Haskell (programming language)|Haskell]] code can be run on Lambda.<ref name='haskell-on-lambda'>{{cite web|url=https://github.com/abailly/aws-lambda-haskell|title=abailly/aws-lambda-haskell: Running Haskell code on AWS Lambda|website=[[GitHub]]|last=Bailly|first=Arnaud|accessdate=16 July 2016|date=14 June 2016}}</ref>

AWS Lambda was designed for use cases such as image or object [[upload]]s to Amazon S3, updates to [[DynamoDB]] tables, responding to website clicks or reacting to sensor readings from an [[Internet of Things|IoT]] connected device. AWS Lambda can also be used to automatically provision back-end services triggered by custom HTTP requests, and "spin down" such services when not in use, to save resources. These custom HTTP requests are configured in AWS API Gateway, which can also handle [[authentication]] and [[authorization]] in conjunction with [[AWS Cognito]].

Unlike Amazon EC2, which is priced by the hour but metered by the second, AWS Lambda is metered in increments of 100 milliseconds. Usage amounts below a documented threshold fall within the AWS Lambda free tier - which does not expire 12 months after account signup, unlike the free tier for some AWS services.<ref name='aws-lambda-pricing'>{{cite web|url=https://aws.amazon.com/lambda/pricing/|title=AWS Lambda - Pricing|accessdate=16 July 2016|website=[[Amazon Web Services]]}}</ref>

Other similar solutions in the market are [[Google Cloud functions]], [[Oracle Cloud Fn]] and [[Azure Functions]].

##See also
* [[Event-driven architecture]]
* [[Serverless Framework]]
* [[Serverless computing]]
* [[Function as a service]]
* [[anonymous function|Lambda function]], the concept of an anonymous computing function, not bound to an identity, which gives Amazon Lambda its name
* [[Oracle Cloud#Platform as a Service (PaaS)|Oracle Cloud Platform]]
* [[Google Cloud Functions]]

##References
{{Reflist|30em}}

##External links
* {{Official website|https://aws.amazon.com/lambda}}

{{Amazon}}
[[Category:Amazon Web Services|Lambda]]
[[Category:Serverless computing]]
