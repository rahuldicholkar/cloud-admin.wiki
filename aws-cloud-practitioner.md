Was practise test 
https://awsboy.com/aws-practice-exams/practitioner/
https://www.examtopics.com/exams/amazon/aws-certified-cloud-practitioner/view/

Aws elasticache 

It is cloud based in memory data store that helps improve performance of the applications.

The data is stored in the primary memory  and not in secondary( disk drive)

It helps in reducing the load off databases for read intensive workloads 

Redis and memcached are open source software applications that are used in memory data stores. 
 This two applications are managed by elasticache

Aws takes care of os maintenance/ patching / optimizations and setups, configuration, monitoring , failures and backups







				Dynamodb 

It is a serverless db which is managed by aws. 

So you do not have to pay for the server as it is managed by aws and you only have to pay for the data and read/ write operations allowing it to scale up or down automatically as per the application without any manual intervention making it perfect fit for serverless architecture. 

It is non relational database 

It is very consistent 

It is integrated with iam for security,authorisation and administration


Dynamo db is a key value database which means that the data is stored in the form of a key value pair when each key is associated with unique data value, allowing for faster retrieval of data by simply referencing the key to access its corresponding value. 


Hands on 

Creating a table 

Open dynamo db
Click on table on the left pane
Click on create table 
Enter the table name 
Enter partition name ( primary key)
Enter sort name ( secondary key if the partition key is the same)
Click on create table. 

Point in time backup 
It provides backup to the tables upto 35 days 

Creating point in time backup 

Click on the database 
Click on the backups 
Click on edit point in time recovery
Check the turn on point in time backup option 
Save changes 

Write data in the table 

Click on the table 
Click on explore table items 
Create item 
Enter the  items or u can  add more column as well
 Click on create 

Query data 

In the left navigation pane, choose Tables.
Choose the Music table from the table list.
Choose Explore table items.
In Scan or query items, make sure that Query is selected.
For the Partition key, enter Acme Band, and then choose Run.

Dynamo db accelerator( DAX ) is a fully managed, highly scalable service built for amazon dynamodb. 

It is fully managed in-memory  cache for dynamodb

It is highly available as it  stores in ram 

Difference betn elasticache and DAX is that dax is only designed for amazon dynamodb whereas elasticache is can be used for any databases. 


Dynamodb global tables 

It is fully managed, multi region and multi active database. 
It makes access to the tables if oen region is unavailable in case of any disaster. 

This ensures high availability of dynamo db


There is no upfront  prices for global tables  and you can opt for pay as you go. 

It ensures that changes made in one db is replicated in other table in another region. 





			Redshift overview

Redshift is postgres based data warehouse. 

It is used for data analytics.

It is 10x better performance than other warehouses, 

It is columnar database ( so it stores of column together rather than rows)

Redshift uses a massively parallel  processing  architecture for processing large volumes of data.

It has a sql interface for performing the queries. 

Bi tools such as aws quick sight and tableau integrate with it. 


Amazon emr

Emr meaning elastic map reduce 

Emr helps produce hadoop clusters ( dig data) to analyse and process vast amounts of data.

It also supports apache spark, hbase, presto and flink


				Amazon athena



Deploying and managing cloud and infrastructure at scale 


Cloud formation is a service of aws that automates the creation and deletion of resources in aws. 

It is also known as infrastructure as a service or infrastructure as a code (IaC) tool. 

How it works 

User creates a template yaml or json file 
The file contains the resources to be created or deleted or modified 
Cloudformation uses the template to create, delete or modify resources

It is used for setting up resources like aws, iam and s3

It helps the user to spend less time on managing the infra and focus on the applications

It saves cost  and high reliable. 

It allows collection of resources to be created and deleted in a single unit. 


Cloud formation can be visualised using infrastructure composer. 

Example : wordpress cloud formation stack 


In the above diagram, u can see the relationship between different services 

 Cloud formation is handy when the same resources  or architect needs to be replicated to different work groups. 



Ami stands for amazon image 
 It is a template to  create a virtual server. Ami service can be  used in json or yaml files to create virtual servers. 

Eip ( elastic public ip address )  
It is a public static ip of an aws account or cloud resource.

It is used to connect to an instance outside the cloud network 

If the instance fails then the same ip can be used to connect to different instances. 


Aws cloud development kit 

If the user doesn't want to create resources using cloud formation that it can also be done using programming language such as python , java and javascript etc 

So the cdk converts the code into yaml or json file 

The code is than compiled in a cloud formation template. 



		

 	Aws elastic beanstalk 

It is developer centric point of view of deploying an application on aws 

No need to manage ec2 , s2 and other other resources, just need to focus on the code. 

Elastic beanstalk is a platform as a service (PaaS)

Beanstalk is a managed service where 
 Instance configuration / os  is done by beanstalk
Deployment strategy can be configured by beanstalk
Capacity provisioning 
Load balancer and auto scaling
Application health monitoring and responsiveness 

3 model architecture of the beanstalk are 

Single instance deployment which is good for dev

LB + ASG : ideal for production and pre-production web applications

ASG : great for non-web applications in productions (workers)




				Aws codedeploy

Code deploy is also used to deploy application on aws automatically

The difference between codedeploy and beanstalk is that codedeploy works for both ec2 and on-premise servers which makes it a hybrid service

So users can upgrade on-premise servers as well. But servers/ instances must be provisioned ahead of time with the codedeploy agent. 


				Codecommit

Before pushing the application code on the servers, it needs to be stored 

This can be done using codecommit ( like github) 



			Aws code build

Its is used to write, compile codes in the cloud 

It is fully managed and serverless 

Highly scalable and available 

Pay as you go pricing ( pay only when u build the service ) 

 
		Code pipeline 

Code commit and code build are connected using code pipeline

Cicd ( continuous integrations and continuous delivery)

Code pipeline is compatible with github, codecommit, codebuild, elastic beanstalk, cloud formation and any other 3rd party applications. 

 				Code architect

Software packages depend on each other to be built and new ones are created.

Storing and retrieving dependencies is called artifact management. 

Traditionally you need to setup your own artifact management 

So aws came up with codeartifact which is an artifact management service for software development. 

It works with all dependencies tools such as maven gradle, npm, yarn, twine, pip etc ….


So its a place to store code dependencies 

So the dependencies can be retrieved by codebuilt and developers. 


     				System manager (SSM)

It helps to manage ec2 instance and on premise servers at any scale.
 
Hence it is called as hybrid service

Most of the common features are : 
You can do automatic patching of all the servers and ec2 instances for enhanced compliance.
You can run commands across the servers directly from ssm 
You can store parameter configuration with the ssm parameter store. 
Ssm works for linux, macos, windows and raspberry pi.

Exam tip : patching across all servers and ec2 instances or running commands across all the servers 

How does ssm service works 


First ssm agent needs to be installed ( just few commands which run in the background) on all the agents which than connects with the main ssm in aws 

Ssm is installed by default on amazon linux ami  and some ubuntu ami. 
If an instance cannot be controlled by ssm then it is probably the issue with the smm on agent. 

Hence all the servers and ec2 instances can be patched  or configured centrally from smm agent by running commands. 




	Session manager - ssm system manager

This allows the user to start a secure shell on an ec2 instance and on-premise servers without ssh access, bastion hosts, or ssh keys. 

So no need of 22 port ( better security)


So from the above diagram, the user is managing the ec2 instance(SMM agent) via session manager by executing commands in the session manager.

It supports linux, windows and macos.

The session log data can be sent to cloud watch or s3. 

Hands on for session manager session

First launch the ec2 instance
 Use amazon linux 
Use t2.micro type 
Uncheck the ssh box
Than iam instance profile needs to be created to all ec2 talk to ssm 
Select ssm managed instance core policy 
Once the iam  instance profile is created, come back to the ec2 page and attach the iam policy 

Now create new  instance 
Once the instance has been created, open the ssm manager 
Open fleet manager  ( so all the instances which are managed by ssm will appear in the fleet manager).
Now open the session manager   ( session manager is used to access the instances and servers ) 

Start the session



			System manager parameter store 

It is used to store configurations of the ec2 instances and on premise servers 
It can store api, passwords and other configurations 
It is serverless( nothing infra to manage), scalable(large amounts of configurations can be stored), durable.
Access to system manager parameter stores can be managed using iam policies.

The configurations which are stored in the parameter store can be encrypted. 

Hands on 
Open system manager 
Click on parameter store 
Click on create parameter 
Give a name and chose standard parameter 
Chose the type of data 
Enter the configurations in value box 
Click on create parameter 

Once done you can delete the parameter 


				Summary

Developer Services - Summary
• CodeCommit: Store code in private git repository (version controlled)
• CodeBuild: Build & test code in AWS
• CodeDeploy: Deploy code onto servers
• CodePipeline: Orchestration of pipeline (from code to build to deploy)
• CodeArtifact: Store software packages / dependencies on AWS
• CodeStar: Unified view for allowing developers to do CICD and code
• Cloud9: Cloud IDE (Integrated Development Environment) with collab
• AWS CDK: Define your cloud infrastructure using a programming language

Developer Services - Summary
• CodeCommit: Store code in private git repository (version controlled)
• CodeBuild: Build & test code in AWS
• CodeDeploy: Deploy code onto servers
• CodePipeline: Orchestration of pipeline (from code to build to deploy)
• CodeArtifact: Store software packages / dependencies on AWS
• CodeStar: Unified view for allowing developers to do CICD and code
• Cloud9: Cloud IDE (Integrated Development Environment) with collab
• AWS CDK: Define your cloud infrastructure using a programming language

				Route 53 

Route 53 is a managed domain name system service of aws 



Dns converts domain names into its equivalent ip address 

How does it works 

When a user enters a domain name into  the website, the browser sends a dns request to the local dns (LDNS)

If the ldns doesn't have the ip address then it starts recursive search.

The ldns asks with the root dns 

The root dns finds the appropriate dns server for the domain name 
The domain server finds the domain name and loads it back to load the page 

Mapping types 

Mapping a hostname to its ip address ( short) = A records 
Mapping a hostname to ipv6(long) = AAAA record
Mapping a hostname to another hostname = CNAME (canonical)
Mapping a hostname to AWS = Alias record 


When a web browser wants to access any application on aws javing an ip 32.45.87.34.
Web browser sends a dns request to route 53 
Route 53 returns a ip address to the web browser 
The web browser used the ip address to connect to the application server
The application server responds back 


Routing polices 
Simple routing policies 
It has no health check 
When a browser requests for a ip address the route 53 comes up with an ip address 

Weighted routing policy 
It has a health checks 
The route 53 will check the weights of the instances and based on the load defined it will route the traffic across the instances 
Hence this makes it act like a load balancer 

Latency routing policy 
The route 53 will make the user route to the server which is closer to him/her to reduce latency

Eg there are two servers , one in mumbai and other one in usa than the user who is trying to access the instance from chennai will be routed to mumbai servers to reduce latency. 

Failover routing policy 
If the primary instance failed then route 3 will route the service to the failover instance .So route 53 will route based on the health of the instance. 


				AWS CLOUDFRONT

cloud front is a content delivery network that helps users to access content faster.

How it works 

Cloudfront uses a network of edge locations around the world to create content 

When a user requests for content, the edge locations provides the content from the edge locations if they have 

If they don't have than it sends a requests to the origin and stores the content at its edge location 

So if the second user asks for the same content than the edge locations with lowest latency 



Benefits 

Provides content with lowest latency. 

 It improves the page load speed 

 It is optimized for media and heavy workloads such as video on demand and live streaming. 


Cloudfront has various origins such as S3 bucket which is used to distribute data and caching files at the edge locations.

To ensure only cloudfront access contents it has enhanced security with cloudfront access control(OAC)

Cloud is used to upload files on S3 which is known as ingress.

Difference between cloudfront and cross region replication


cloud front
Cross region replication
It is stored at global edge n/w
It has to be setup at each region where u want replication to happen 


Files are cached for short period (maybe a day)
Files are updated in real time


Great for static content that must be available everywhere
Great for dynamic content that needed in few region at low latency


Data can only be read 
















Hands on 

Create a bucket first  
Add some items to cloud front
Open cloud front 
Soo now s3 bucket policy needs to be setup for cloufdfront to access the same.

Copy the s3 bucket policy fron the cloudfront shortcut or from the cloudfront > origins > click on the orgin and click on copy
 And paste the policy in the s3 bucket policy

Copy the cloud formation distribution domanin name and paste it. 

Done 

The pages will be loaded faster 



			S3 Transfer Acceleration

S3 buckets are linked to only one region

Soo to transfer files from one region is s3 in another region 
This can be speed up using the following process 



File is being uploaded from us to australia 
The file is transferred to one edge location in usa using public network and from the edge location it is transferred to s3 bucket in aus using private network 



    		Summary
		


	
			Aws global accelerator 


Application is deployed in India and if everyone around the globe wants to access it than they will be routed to the closed edge location and then the edge location will be providing all the data 

This will ensure the application which is located in India is highly available  across the globe

Soo 2 anycast ip are created for application and the traffic is sent through the edge locations 



Diff betn global acc and cloudfront

Cloudfront  - content delivery network 
It improves performance of catchable content ( media and images) 
Content is served at the edge

Global acc
No caching, proxy packets at the edge to the application running 
Improves performance for a wide range of applications over tcp and udp 


				Aws wavelengths 

So basically it is built for applications which need ultra low latency. 

So the 5g infrastructure is provided by the telecommunications providers but it is still managed by aws 

So some services like ec2, ebs, vpc are are deployed at the edge have 5g networks so when you use a mobile service to access these services, u will get the data with ultra low latency as the device is connected to the edge locations of 5g networks 

There are no additional charges or services agreements for aws agreements.

Examples are : real time gaming, AR/VR, live streaming, ML assisted diagnostics, connected vehicles. 

Exam tip : any questions related to 5 g networks with ultra low latency

					Aws outposts 

Hybrid cloud = companies who make use of aws as well as on premise servers are called hybrid cloud. 

Aws outposts are server racks that provide the same aws infrastructure servers ,api, and tools to build own on premise servers 

Aws  will set up and manage the racks within the on-premise infrastructure and you can start using aws services.

The organisation is responsible for  the  security of the racks. 


Benefits 

It has low latency to the on premise systems 
Local data processing ( as the processing never leaves the premise)
Data residency : the data never leaves the organisation (security)
Easier migration from on-premise to cloud ( since both are present in same region)
Fully managed service as it is managed by aws

Some one the common services which are provided by aws are
Ec2
Ebs 
S3 
Emr
Eks
Ecs
Rds


					Aws Local Zones 

So  a region may have many availability zones to provide low latency to applications  but apart from this the regions can have more availability zones to reduce more latency , new local zones can be created for applications who require low latency. 

Some of the services which can be made available at the local zones are ec2, ebs , ecs, rds , elasticache and direct connect. 


			Global applications architecture 

Single regions, single az 

 It has low availability  and there will be latency  if the users are global 

Single regions , multiple az 

The avaialbility will be high but the latency will stil be low 

Multiple regions, active passive 
Hight availability as more than one region
Since the az will be 1 in each regions the users will be active and will be able to read write in one regions but may only read data from other as it will be used to replication.  The latency will be imrpoved  but stil there will be some latency.

Multiple regions , active-active 
Bother the az will be active unlike the previous one soo there will be  low latency




				Quiz

Quiz 
AWS Wavelength is an AWS Infrastructure offering optimized for mobile edge computing applications. Wavelength combines the high bandwidth and ultra-low latency of 5G networks with AWS compute and storage services to enable developers to innovate and build a whole new class of applications.
Amazon S3 Transfer Acceleration enables fast, easy, and secure transfers of files over long distances between your client and an S3 bucket. Transfer Acceleration takes advantage of Amazon CloudFront’s globally distributed edge locations. As the data arrives at an edge location, data is routed to Amazon S3 over an optimized network path.
CloudFront uses Edge Location to cache content, and therefore bring more of your content closer to your viewers to improve read performance.
AWS Outposts bring native AWS services, infrastructure, and operating models to virtually any data center, co-location space, or on-premises facility.
Route 53 features are (non exhaustive list): Domain Registration, DNS, Health Checks, Routing Policy

You can use AWS WAF web access control lists (web ACLs) to help minimize the effects of a distributed denial of service (DDoS) attack. For additional protection against DDoS attacks, AWS also provides AWS Shield Standard and AWS Shield Advanced.

				Cloud integrations sections 

Deploying multiple applications may require applications to interact with each other 
This interactions can be done in two ways 
Synchronous communication : both the applications are directly connected 
Asynchronous communication : applications are not directly coupled and there is a queue in between them 



The problem with synchronous communication is that if there is too much spike in the traffic or request to encode a large amount of videos (1000) then it could be problematic.

Hence it is better to use an asynchronous method where the couples are decoupled. 

Decoupling is doing using 
Sqs (QUEUE MODEL)
Sns (pub/sub model)
Kinesis ( real time data stream model)

Sqs - simple queue service 


In the sqs model the producers send messages in the sqs queue. The producers could be one or many. 
The messages from the queue are then pulled by the customers which then processes the messages ( maybe video processing) and then the messages are deleted from the queue. 

So it is one of the very old service in aws
It is fully managed by aws and used to decouple applications 
It can scale from 1 msg per second to 1000 msgs per second
i t has a default retention of 4014 days which means the messages needs to be decoded or processed within the limit. 
The messages are deleted once they are processed. 
It has a low latency of less than 10 milliseconds
No limit on how many messages in the queue. 


Example 
Fifo queue is an example of sqs queue since the messages are decoded in a queue and not randomly

Hands on 

Open sqs 
Create a queue using standard queue 
Keep to default settings 
Create a queue  
open the queue created and click on send and receive message 
Then send a msg 
Messages will be received in specified duration 

Done 


				Kinesis 



Kinesis is used to process big data such as live data streaming 

Information is gathered from from iot devices, click streams or metrics and logs which is then processed using amazon kinesis data streams 

Then amazon data firehouse is used to move the data to destinations which could be amazon s3 or amazon redshift. 

Amazon sns (simple notification service ) 

If the user wants to send notifications to more than one user than sns service is used 
The producer will send the message to one service which is sns and than the sns will send service to all it customers 

The producer is the event publisher who sends message  to the sns and the consumers are the subscribers who are subscribed to the the sns and would receive all the informations 

In real time the subscribers could be lambda, sms and mobile applications , https ,sqs ,amazon data firehose.



Quiz
Amazon MQ is a managed message broker service for Apache ActiveMQ and RabbitMQ that makes it easy to set up and operate message brokers in the cloud.
Amazon Simple Notification Service (SNS) is a highly available, durable, secure, fully managed pub/sub messaging service that enables you to decouple microservices, distributed systems, and serverless applications. It uses a push-based system.
Amazon Kinesis makes it easy to collect, process, and analyze real-time, streaming data so you can get timely insights and react quickly to new information. Kinesis offers four services: Data Firehose, Data Analytics, Data Streams, Video Streams.
When using SQS or SNS, you apply the "decouple your applications” principle. This means that IT systems should be designed in a way that reduces interdependencies—a change or a failure in one component should not cascade to other components.
Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. It uses a pull-based system.


		Cloud watch metrics and cloudwatch alarms

Cloud watch is used to provide data and tracks all the services that has been utilised on aws 

It can analyse the ec2 utilisation, status checks and networks 

For ebs  volumes user can get read write metrics 

For s3 user can get bucketsize bytes, number of objects and all requests

User can create own custom metrics as well 

 		Amazon cloudwatch alarms 

If the metric of any service goes beyond any specific threshold than user can set an alarm. 

Eg. 
Autoscalling group : to inc or dec ec2 instances automatically. 

Ec2 : reboot, recover and delete ec2 instance 

Sns : send a notification into sns topic 

User can create a billing alarm 

Alarm states : there are 3 types of alarm states 

OK : when the metric is within the threshold 

INSUFFICENT_DATA : when metrics data is not sufficient to make a decision

ALARM : when the metric is above the threshold

Hands on 

Create an alarm in cloudwatch 
Go to cloudwatch 
Click on all alarm > create alarm > select the service 
Add email id 

 
Cloudwatch logs 

Cloudwatch can collect logs from a variety of services on aws. 
Such as elastic beanstalk, ec2, aws lambda, cloudtrail , route 53 etc 

Cloudwatch logs for ec2 instance 

By default the ec2 instance will not send logs to cloudwatch 
Cloudwatch logs agent need to be created on the ec2 instances 

Cloudwatch log agent can  be setup on on-premise servers as well. 
So its a hybrid service 



Aws cloudwatch events ( events bridge)

It allows applications with services together.

If there are any real time changes to the applications or services which are done then the user can get notified. 

It can store schema event on the registry which other developers can get access easily. 




			Cloud trail

 It provides governance audits and compliance to the aws account

This service is enabled by default 

It gets a history of calls/ api calls that we made with ur aws account by 
Console 
Cli
Sdk 
Aws services 
If any users deletes anything from the aws , it is recorded in the cloud train logs which then  can be uploaded to cloudwatch logs or s3 for long term retention. 



X-ray overview 
Xray is a debugging tool which allows users to debug the logs of different services as well services outside aws before deploying in prod



			Amazon codeguru

It is ml powered automated code review and code performance analyzer 

Codeguru reviewer : The code needs to be uploaded in a repository which then the code reviewer analyses the code, finds a bug if any and spots any memory leaks. 

Codeguru profiler : it gives application performance recommendations and cost improvements during run time ( prod) in real time. 


Summary




Quiz1

The CloudWatch Alarms feature allows you to watch CloudWatch metrics and to receive notifications when the metrics fall outside of the levels (high or low thresholds) that you configure.
AWS X-Ray helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture.
AWS Health Dashboard provides alerts and remediation guidance when AWS is experiencing events that may impact you.
Amazon CloudWatch is a monitoring service for AWS cloud resources and the applications you run on AWS. You can use Amazon CloudWatch to collect and track metrics, collect and monitor log files, and set alarms.
AWS CloudTrail is a web service that records activity made on your account and delivers log files to your Amazon S3 bucket. AWS CloudTrail is a service that enables governance, compliance, operational auditing, and risk auditing of your AWS account
Amazon CodeGuru is a developer tool that provides intelligent recommendations to improve code quality and identify an application’s most expensive lines of code.
You can use Amazon CloudWatch Logs to monitor, store, and access your log files from Amazon Elastic Compute Cloud (Amazon EC2) instances, AWS CloudTrail, Route 53, and other sources.
				VPC 

Things to know in vpc 
vpc , subnets , internet gateways, NAT gateways 
Security groups, networks acl(nacl) vpc flow logs
Vpc perring, vpc endpoints 
Site to site vpn & direct connect
Transit gateway


		
			IP ADDRESSES IN AWS 
	
Its a protocol used to connect to the internet

Ec2 instances gets new ip address every time when they log in and log out 
Private ipv4 can be used on private networks such as internal aws networking which has an ip address of 192.168.1.1

Private ip address is fixed for ec2 instance even if you start or stop 

Elastic ip address  : its a service in aws which attaches fixed ip address to ec2 instances 

All the public ip address are charged upto 0.005 usd per hour 

Ipv6 is have more ip address than ipv4  3.4X10*38
Its free 
But there is no private ip address


			Vpc 

Vpc is a virtual private cloud to deploy  resources for eg ec2 instance 

Vpc is linked within the region so if there are multiple vpc than there will be multiple az

Within the vpc there will be subnets 
Soo subnets allows you to partition your network inside the vpc 
Subnet is associated with az 

One az can have more than one subnets 

Public subnet : it is accessible from the internet 
Private subnet  : not accessible from the internet 

To define access between  internet and between subnets we use route tables 

The ec2 instances and the load balancers are created in public subnet 

Databases can be placed in private subnet which does not require the internet ( more secure).







So the aws cloud has regions and in each regions there  is a a vpc and vpc will have cidr range ( ip address range which is allowed within the vpc ) 

The vpc can go across two or three az each az having its own public subnet and private subnet 

All the subnets can launch ec2 instances 


How do we define internet to these subnets 

 The instances from the vpc can be connected to the internet using network gateways 

For private subnets the instances can be accessed using NAT gateway ( aws managed service) 









	Network acl ( access control list)  and security groups 

It is a firewall which controls the traffic to and from the subnet 

It can have allow and deny rules 

It is attached at the subnet levels 

Its rules only include ip addresses 

Security groups 

It is a firewall that controls to and from ec2 instances 
Can only have allow rules 
Rules include ip address and other security groups 








				Vpc flow logs 
It contains all the information about the ip address going to the interfaces
This can contain vpc flow logs, elastic network flow logs( virtual network card), elastic subnets. 

It helps to troubleshoot connectivity issues betn 
Subnet to subnet 
Subnet to internet 
Internet to subnet. 

 It also manages  network information of the aws managed services like elastic load balancer, elasticache, aurora, rds etc..

The network information can be stored in s3 buckets, aws cloudwatch logs and amazon data firehose. 

			Vpc peering 

It is a networking feature which allows two vpc to connect with each as if they were in the same network.

The vpc cidr needs to be different of both the vpc as  two vpc cant have same cidr blocks 

Vpc is not transitive which means if a is connected to b and c than its is not possible to communicate between b and c

 			
Vpc endpoints 

Vpc endpoints is used to connect to aws services using private network instead of public www network 

This ensures better security and low latency

Suppose a  3rd party vendor is having a service for the customers in their private vpc and if you want to access the same in your vpc than this can be doing using vpc end points 
 This can be also done using vpc peering but it's not scalable . hence vpc endpoints is used 

So from their end they will have to create a network load balancer and from your end will have to create an elastic network interface and a private network is established between the load balancer and elastic network interface. 



Hybrid cloud concept :  site to site connect 

If the user was to connect on premise data centers to the  vpc on the cloud than this can be done using site to site vpn 

The data will be encrypted by the vpc and sent to the vpc of the private cloud 














For site to site vpn to work the data centers needs to have customer gateway (CGW) and the vpn ec2  on private subnet needs to have virtual private gateway(VGW)

Direct connect (DX) : the data centers can be connected to the private cloud vpc using physical cables which is more secure and reliable but is more time consuming to establish. 
			Aws client vpn 

It connects users from their personal cmputer to access the private network in aws and on premise 

 It allows users to connect to ec2 in private  subnet using private ip address. 

			Aws transit gateway 

Connecting 100’s of vpc together along with on premise infra like data centers could be very complicated hence to solve this issue transit gateway is introduced . It is a star topology where all the infra and vpc are connected to the transit gateway. 






			QUIZ

NAT Gateways allow your instances in your private subnets to access the Internet while remaining private, and are managed by AWS.
A public subnet is accessible from the Internet while a private subnet is not accessible from the Internet.
A network access control list (NACL) is an optional layer of security for your VPC that acts as a firewall for controlling traffic in and out of one or more subnets. They have both ALLOW and DENY rules.
Transit Gateway connects thousands of VPC and on-premises networks together in a single gateway.
VPC Peering connection is a networking connection between two VPCs using AWS' network.
A virtual private cloud (VPC) is a virtual network dedicated to your AWS account. It is logically isolated from other virtual networks in the AWS Cloud. You can launch your AWS resources, such as Amazon EC2 instances, into your VPC.
AWS Direct Connect is a cloud service solution that makes it easy to establish a dedicated private network connection from your premises to AWS.
An internet gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet.




			Aws shared responsibility model

For rds 
Aws responsibility 
Automated Os patching 
Automated db patching 
Manage underlying instance (ec2) and disable ssh access

Users responsibility 
Check ports , ip , and security group policies are proper 
         In database user creation and permissions 
Creating a db with or without public access 
Ensure parameter groups or db is configured to allow only ssl connections. ( it means the user needs to check and modify the db settings and check only users with ssl (secure sockets layer ) encryption have access. 
 
User should ensure database encryption settings are enabled 

Example of s3 
Aws responsibility 
To provide unlimited storage 
To guarantee encryption when enabled by the user 
To ensure separation of data of different accounts 
To protect data from aws employees.
User responsibility
Bucket policy / bucket setting  
Bucket configuration 
Iam policy and roles 
Enabling bucket encryption













			Ddos attack 

The distributed denial of service is a cybercrime committed by attackers which floods the application server of the user with multiple requests making it inaccessible. 

The aws provides some features to protect against ddos attacks
Aws shield standard : it protects the users applications and websites against the ddos attacks at no extra cost 
Aws shield advanced : it provides advanced protections 24/7
Aws WAF : aws web application firewall is a method to protect web applications from malicious attacks as it allows users to configure rules to filter web requests based on IP address, HTTP header, content requested effectively by blocking harmful content and allowing legitimate requests to pass through. 


Cloudfront and route 53 : they provide protection by providing global edge network.
Aws shield service : 
It is provided by the aws for free 
Protection against ddos attacks or any other layer 3 /4 attacks 


Aws shield advanced 
Optional ddos mitigation service ( 3000$ per month)
24/7 response team support


Aws waf : web application firewall 

Protects your web applications from layer 7 
Users can define web acl ( access control list) which can filter out request based on ip address, https header and content request. 
It also protects the user from sql injection and cross site scripting 

Sql injection ( just for knowledge) : user executes a malicious query in the db which gathers user sensitive information which is not intended to be displayed. 

Cross site scripting ( just for knowledge) : attacker sends a link to the user and when the user clicks on it, a code is executed in the backend which can steal users credentials and other cookies 


				Aws network firewall 
 It protects the vpc from layer 3 and 4 layer 
It can inspect connections from vpc to vpc, outbound to internet, inbound from internet , direct connect and site to site connect. 









The network firewall can be enabled if the vpc route tables are modified to send traffic through the firewalls . 

				aws firewall manager 

It is a service which manages all the security rules of all accounts of an aws organisation.
So it manages security groups of waf, shield, network firewall
Once the firewall manager is set, the rules will be applied to all the current and futures accounts of aws organisation. 

				Penetration testing 
Attacking their own system to check the security of the system for 8 major services like aurora , rds ,ec2 , elb,cloudfront, nat gateways. 
Note: this does not include ddos or simulated ddos attack or port flooding.

	Encryption at rest vs encryption at transit 

Encryption at rest meaning when the data is stored at a place for eg s3 or efs or har drive or rds.

Encryption at transit is when the data is moved from one to another for eg from efs to s3 , or transferring data from on premise to aws or betn ec2 instance dynamodb.

So encryption are of two types 
Encryption at rest 
Encryption at transit

Both encryption use encryption keys 

Aws kms ( key management service) 
The aws manages the keys for the device. We can just define who can access the data.
Soo encryption can be opted for ebs, rds, redshift, efs, s3

The encryption is automatically enabled for s3 glacier and could trail and storage gateway. 

Cloud hsm ( hardware security module)

In this the key is managed by the user 

The hardware is managed by the aws. The user will have cloudhsm service soo that user can manage the clouldhsm client using using ssl connection

Types of kms keys 
Customer managed key 
Keys are managed by the user . enabled and  disabled by the user. 
The user can change the key after a year.
 
Users can bring their own key. 

User managed keys 
These are managed on behalf of users by the aws 
User by aws services 

Aws owned keys 
It is a collection of keys which aws owns and manages a number of accounts 
Aws can use to protect the resources in your account 
The keys cant be viewed by the users 

Cloudhsm keys : ( cloud store ) 
The keys are generated from the cloud hsm hard drive 
The cryptographic changes are performed within the hsm cluster. 

Hands on for kms 
Create a volume ( go to ec2 > volume > create volume > gp2 > size 1gb> check mark encrpytion > kms key chose default > 

—---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

		Aws certificate manager 

It provides provision, manging and deploymentof ssl/tls certificates 

ssl /tls certificates are used for in-flight encryption for websites (through https endpoints)
Https is a better version of http . https is encryption whereas https is plain text







The application load balancer is connected to the ec2 instances via http protocol. 
Awis connected which provisions and maintains tls certificates which allows the clients to access the ec2 instances securly via the alb. 

“In this setup, a user connects to the application via HTTPS. The ALB, using the TLS certificate from ACM, decrypts the traffic and forwards it as HTTP to the EC2 instances within the Auto Scaling group. This architecture ensures secure communication and high availability for the application. “

			Aws secrets manager 
It is used to store secrets 
The secrets can be automatically roasted using lambda function 
The secrets can be  changed after x no of days 
It can be integrated with rds(postgre, mysql)
Secrets are encrypted using lambda functions.

		Aws artifact 

It is a portal that gives you access on demand to compliance and audits 
It can also access and track baa and hipaa reports of an account in an organisation. 
Can be used to support internal audit and compliance. 

		Aws guard duty 
It is an intelligent threat discovery service used to protect aws account. 
It uses machine leaning tools, anomaly detection and 3rd party software to detect 
It has a 30 days free trial and does not require you to install any software. 

It protects the users from cryptocurrency attacks 









The guardduty involves vpc logs, cloudtrail logs, dns logs and other optional features as well . The guard duty then creates an event and sends it to eventbridge if it finds any threats. The event bride automates and takes action via aws lambda or can send sns notification to the user. 


Aws inspector 
It automatically scans for aws services for vulnerabilities , network leak and workloads and security 

Ec2 
First aws system manager agent needs to be leaded on ec2 
Then the system manager checks the security of the ec2

If it finds any threat then it is sent to the security hub which then sends the data to eventbridge for further actions.

Aws config 

It helps in auditing and compliance of aws resources 
It records configurations and any changes that has been done 
It has a possibility of storing data in s3 and analyzed it in athena 

Things which can be resolved by aws config 
Unrestricted ssh  access to the security groups 
Check if buckets have public access
Check how many times alb configurations have changed over time. 
User will get sns alerts if any changes has been made. 

Aws macie

It is fully managed data security and date privacy service in aws that uses machine learning and pathen matching thacniques to identity personal onformation in s3 buckets. 








Soo the personal identifiable  information  (PII) which is located in s3 bucket is identified in macie and than it is notified via amazon eventbridge or could be integrated with was lambda to take necessary actions. 

Aws security hub 
It is a central security hub where all the security resources can be managed centrally. 









Aws detective 
Once the security has been found by guard duty, macie and security hub the aws detective analysis and finds out the root cause using machine learning and graphs 







Quiz

Data at rest means data stored or archived on a device.


The customer is responsible for firewall and network configuration. Customers are responsible for "Security IN the Cloud". It also includes server-side encryption, client-side data protection, customer data protection, etc.
This was discussed in Lecture 183: Shared Responsibility Model: Reminders & Examples


Amazon Macie is a security service that uses machine learning to automatically discover, classify, and protect sensitive data in AWS, such as personally identifiable information (PII) or intellectual property.


Amazon Detective makes it easy to analyze, investigate, and quickly identify the root cause of potential security issues or suspicious activities.


AWS WAF is a web application firewall that helps protect your web applications or APIs against common web exploits that may affect availability, compromise security, or consume excessive resources.


AWS Artifact is your go-to, central resource for compliance-related information that matters to you.


Penetration Testing is allowed without prior approval on 8 services. DDoS, port flooding and protocol flooding are examples of prohibited activities.


AWS Config is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources.


AWS Certificate Manager is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources.


AWS is responsible for patching and fixing flaws within the infrastructure, but customers are responsible for patching their guest OS and applications. Shared Controls also includes Configuration Management, and Awareness and Training.
This was discussed in Lecture 183: Shared Responsibility Model: Reminders & Examples


AWS Security Hub provides you with a comprehensive view of your security state within AWS and your compliance with security standards and best practices.


AWS KMS is a managed service that enables you to easily create and control the keys used for cryptographic operations. It is managed by AWS.


Amazon Inspector is an automated security assessment service that helps improve the security and compliance of applications deployed on AWS. It helps you test the network accessibility of your Amazon EC2 instances and the security state of your applications running on the instances.


This is an action that does not require the root user. By default, only the root user can access the billing dashboard, but you can attach a policy to an IAM user for it to access the billing dashboard
This was discussed in Lecture 200: Root User Privileges


AWS is responsible for protecting hardware. AWS is responsible for "Security OF the Cloud". AWS is also responsible for the infrastructure that runs all services in the AWS Cloud, etc.
This was discussed in Lecture 183: Shared Responsibility Model: Reminders & Examples


Shield is only used to safeguard running applications from DDoS attacks.
This was discussed in Lecture 184: DDoS Protection: WAF & Shield


Amazon GuardDuty is a threat detection service that continuously monitors for malicious activity and unauthorized behavior to protect your AWS accounts and workloads.


This is not a situation where you should contact the AWS Abuse team. The situations where you should contact the AWS Abuse team are: Spam, Port scanning, DoS or DDoS attacks, Intrusion attempts, Hosting objectionable or copyrighted content, Distributing malware.





Machine learning 

Amazon rekognition 
It finds objects, texts, files, videos using machine learnig 
It is use for labelling 
Content moderation
Object identification
Face detection
Pathing


Amazon transcribe 
Automatically trnaslates speed to text 
It uses asr ( automatic speech to text ) and it can remove pll ( personal identifiable information) 
It can understand multi lingual audio
User case : transcribes customer service calls. 
Automate close captioninig and transcribing 

Amazon polly 
Turn text to speech 

Amazon translate 
Language translation
 
Lex + connect overview 
It is like alexa 
Automatic speech  to text conversion
Helps to build chatbots or call centers 

Amazon connect 
Receive calls , create contact flows and create virtual contact center

Amazon comprehend 
It is for natural language processing 
It is a fully managed and serverless service. 

Users machine learning and finds insights in a text. 
Language of the text 
Extracts phrases people and private information 
Understands positive and negative text 
Organises text files by topics 

Sagemaker overview

It is a fully managed service for developers for building ml models 

Amazon kendra 

It is fully managed service to search documents 
It can search for answer from all type of files 


Amazon personalize 
Its a service built for personalise recommendations 
Used for purchasing and give recommendations to the users .

Amazon textract 

It is a service used to extract text from the document, hand writing and  document and present it in an exact manner 
Eg . financial services 
Healthcare and public sector 



Quiz

Amazon Transcribe is an AWS service that makes it easy for customers to convert speech-to-text. Amazon Polly is a service that turns text into lifelike speech.
This was discussed in Lecture 205: Polly Overview


Amazon Lex is a service for building conversational interfaces into any application using voice and text. Lex provides the advanced deep learning functionalities of automatic speech recognition (ASR) for converting speech to text, and natural language understanding (NLU) to recognize the intent of the text, to enable you to build applications with highly engaging user experiences and lifelike conversational interactions.


Amazon Rekognition makes it easy to add image and video analysis to your applications using proven, highly scalable, deep learning technology that requires no machine learning expertise to use.


Amazon Personalize is a machine learning service that makes it easy for developers to create individualized recommendations for customers using their applications.


Amazon Comprehend is a natural language processing (NLP) service that uses machine learning to find meaning and insights in text.


Amazon Translate is a neural machine translation service that delivers fast, high-quality, and affordable language translation.
This was discussed in Lecture 206: Translate Overview


Amazon SageMaker is a fully managed service that provides every developer and data scientist with the ability to build, train, and deploy machine learning (ML) models quickly. SageMaker removes the heavy lifting from each step of the machine learning process to make it easier to develop high quality models.


Amazon Transcribe is an AWS service that makes it easy for customers to convert speech-to-text.


Amazon Kendra is a highly accurate and easy to use enterprise search service that’s powered by machine learning.


Amazon Forecast is a fully managed service that uses machine learning to deliver highly accurate forecasts.




Aws organisations 

 Its  a  global service 
Allows to manage multiple accounts 

Consolidated payment across all accounts - single payment method
Pricing benefits for aggregated usage - volume discount for ec2, s3 …
Pooling of reserved ec2 instance for optimal savings 

Api is available to automate account creation 

Accounts can be restricted using service control polices (SCP)
The scp can be applied at the OU or account level but it does not affect the master account.
Scp can be applied to the user and roles of an account including the admin account but cannot be applied service linked roles 
Scp must have explicit allow ( by default it does not have allow)

Use cases 
Restrict access to certain services  for eg emr 
Enforce pci compliance by disabling services. 


Multi account strategies 

Multi accounts can be created in two ways 1. Multi account or 2. Single account and multi vpc. So  multi accounts must be preferred
Couldtrail must be on on all account and logs must be sent to s3 
Cloudwatch logs need to be sent to a central logging account.
Use tagging standards for billing purposes.

Hands on 
Aws organisation is a global service 

Aws consolidated billing 
Combine all the usage all the  volume across all the  accounts to share volume pricing 
One bill - gets one bill across all the aws accounts 

Aws control tower 

Easy method to setup and govern and complaint multi account aws environment for best practices ( so no need to create accounts and set iam permissions individually)

Benefits 
Iam policies can be setup automatically in just few clicks 
Ongoing policy can be automated using guardtrails.
Policy violations can be detected
Compliance can be monitored interactively through control tower.

Hands on 

Some regions can be denied.
Enable couldtrails 
Kms is optional 
Process will take a lot of time 

Aws resource access manager 

Resources can be shared with other accounts 
So for example if the vpc is shared then all the resources inside the vpc  can be shared with other accounts such as rds and all .
 
Aws service catalog
Some of the users dosent know to use the services of aws 
Soo they just use the self service portal to access some specific services which are allowed by the admins which include vms, databases, storage options etc…

To have self service catalog aws service catalog is created 

As an admin, products are created and put in a portfolio and create permissions 
As a user you login to portal to the portfolio and access all the services which are allowed 
In the portfolio 

Pricing models of cloud 
It has 4 models 
Pay as you go : agile and responsive 
Save when u reserve : minimise risks , 
Pay less by using more ?: volume based discounts 
Pay less as aws grows 

Free services 
Iam , vpc , consolidated billing, beanstalk, conudformation, auto scaling groups.

T2.micro is free 

Compute pricing ec2 
Noly charge for u use 
Charge only for the number of instances and configurations like physical capacity, regions size, os and software, instance tpye and instance size. 

on -demand instance 
Minimum of 60s 
Pay per second 

Reserved instance 
Upto 75% discount compared to on demand on hourly rate 

Spot instance 
 90% discount compared to on demand on hourly rate

Dedicated host 
On demand 
Reservation for 1 yeat 

Lambda & ecs 
Lambde 
Pay per call 
Pay per duration 

Ecs 
Ec2 launch type model : no additional fees, you pay for aws resources stored and created in your application

Fargat : pay for cpu and memory resources allocated to your application in your containers.

S3 

















Plan saving overview 

Ec2 savings plan 
72% discount as compared to on demand 
Upfront has bigged discounts 

Compute savings plan 
66 % discount regardless of region , size and family and os 

Machine learning savings plan 
Go to cost explorer console and setup cost saving plan 



Computer optimizer overview 
It reduces cost and improves performances by recommending 

Uses machine learning to analyze resources configurations and utilization cloudwatch metrics. 

It lowers cost by 25% 
Recommendations can be exported to s3. 

Billing and costing tools 
Estimating cost in the cloud 
It has pricing calculator 
ESTIMATes costs for solutions architect 

Each service can be added and can check the pricing. 
You will get an estimate for entire year 


How to track cost on aws 

This can be done in various methods 
Billing and cost management dashboard 
This will show all the costs and services which are being utilised and their costs.
It also forecasts costs for the month. 


Allocation tags can be used to find the cost of each service 
Or tags can be used to group resources and manage their bills 
if the resources use cloudformation then they will be tagged the same way and billing will be simpler.  

So users can use aws resource groups service to tag resources together to manage 

Cost and usage reports can be downloaded from the  billing and cost management. 

`billing alarm in cloud watch 

tHe billing metric is stored in us east -1 

Billing alarm can be setup  to check if the service has gone beyond the threshold and it will send a mail notification to the user. 

Budgets 
 
Budgets are created to check the cost goes beyond budget or beyond forecasts 
There are 4 types of budgets 
Usage 
Cost 
Reservation 
Savings

For reserved instances (RI) the budget service tracks the utilizations of the reserved instance , rds , elasticache, redshift. 

User can get upto 5 sns notifications per budget 

Users can filter the budget as per the accounts , tags , instance type , regions , services, az, api operations etc .. 
The first 2 budgets are then the user needs to pay 0.02 $ per budget .


Aws cost anomaly detection 

It automatically detects your spending and detects unusual spending using machine learning. 
No need to define threshold
Once the unusual spending is sends a notification to the user and finds the root cause. 

Trusted advisor 

It is a service which does assessment on a high level for eg 1. Do you have a snapshot of ebs 2. Do you have rds public snapshots 3. Do you have iam policies assigned?

Soo it checks and has recommendations in 6 categories 
Cost optimization
Security
Fault tolerance 
Operational excellance 
Performance 
Service limits 

 



Quiz
Service control policies (SCPs) are a type of organization policy that you can use to manage permissions in your organization. An SCP spans all IAM users, groups, and roles, including the AWS account root user.


AWS Control Tower offers the easiest way to set up and govern a new, secure, multi-account AWS environment. It establishes a landing zone that is based on best-practices blueprints, and enables governance using guardrails you can choose from a pre-packaged list.


AWS Trusted Advisor is an online tool that provides you real time guidance to help you provision your resources following AWS best practices, including performance, security, and fault tolerance, but also cost optimization and service limits.
This was discussed in Lecture 230: AWS Trusted Advisor


AWS Organizations does not offer faster access to the AWS Support.
This was discussed in Lecture 214: Organizations Overview


Business Support Plan is the most cost-effective option that offers 24x7 phone, email, and chat support.


The AWS Simple Monthly Calculator is an easy-to-use online tool that enables you to estimate their architecture solution monthly cost of AWS services for your use case based on your expected usage. It is being replaced by AWS Pricing Calculator.


The Enterprise Support Plan comes with a business-critical system down response under 15 minutes and offers access to a Technical Account Manager, as well as a Concierge Support Team. It is the only plan to have these features.


AWS Pricing Calculator is a web based service that you can use to create cost estimates to suit your AWS use cases. AWS Pricing Calculator is useful both for people who have never used AWS and for those who want to reorganize or expand their usage.


You can assign metadata to your AWS resources in the form of tags. Tags can help you manage, identify, organize, search for, and filter resources.


AWS Budgets gives you the ability to set custom budgets that alert you when your costs or usage exceed (or are forecasted to exceed) your budgeted amount. Difference with CloudWatch Billing Alarms: CloudWatch Billing Alarms only send alerts when your costs and usage are exceeding your budget, not when it is forecasted to exceed your budget, while AWS Budgets does both.


Cost Explorer can be used to forecast usage up to 12 months based on the previous usage. It can also be used to choose an optimal Savings Plan. Cost Explorer has an easy-to-use interface that lets you visualize, understand, and manage your AWS costs and usage over time.
This was discussed in Lecture 226: Tracking Costs in the Cloud - Billing Dashboard, Cost Allocation Tags, Reports


AWS Compute Optimizer recommends optimal AWS resources for your workloads to reduce costs and improve performance by using machine learning to analyze historical utilization metrics.
This was discussed in Lecture 223: Compute Optimizer Overview


These services are free to use. Be careful, the resources created in Elastic Beanstalk (as well as in CloudFormation and Auto Scaling Groups) are not free.


CloudFront pricing is different across different geographic regions.


When the upfront payment is higher, the discount is bigger.


Inbound data transfer in the S3 region is free.


The added data storage by EBS Snapshots are added cost in GB per month to EBS pricing. Other EBS pricing factors are: Volume type, Provisioned storage volume, IOPS, etc.
This was discussed in Lecture 221: Pricing Models of the Cloud


Compute Savings Plans provide the most flexibility and help to reduce your costs by up to 66% in exchange for a commitment to a consistent amount of usage for a 1 or 3 year term. These plans automatically apply to EC2 instance usage regardless of instance family, size, AZ, region, OS or tenancy, and also apply to Fargate or Lambda usage.
This was discussed in Lecture 222: Savings Plan Overview


With Linux EC2 instances, you pay per second of compute capacity. There is also a minimum of 60s of use.


Reservations are available for EC2 Reserved Instances, DynamoDB Reserved Capacity, ElastiCache Reserved Nodes, RDS Reserved Instance, Redshift Reserved Nodes. Reservations allow you to minimize risks, predictably manage budgets and comply with long-term requirements.
This was discussed in Lecture 221: Pricing Models of the Cloud


Reserved Instances are good and more cost-effective (up to 69% discount compared to On-demand pricing, depending on the upfront) for long workloads. You can reserve instances for 1 or 3 years in RDS.
This was discussed in Lecture 221: Pricing Models of the Cloud



				Advanced identity 

Security token service overview 

This service provides the user to create temporary limited privileges to access your aws resources. 

These are short time access and the user can configure the expiration 

Suppose if  a user needs a role in IAM then they will assume and send a request to sns. The sns service will return a temporary access key so that the user can access aws resources . 


Amazon cognito overview 

If users want to create a web applications and would have to manage users on aws than it can be done using cognito 

Aws directory services 

Aws has directory services just like microsoft active directory
They are of 3 types 
Aws managed microsoft ad 
It creates your own ad in aws and users can be managed locally and it support mfa 
It establishes a “trust” connections with one premise ad 




AD connector 
It is directory gateway(proxy) to redirect to on-premise AD and it does supports mfa
Users are managed on the on-premise AD

Simple AD
It is AD compatible managed directory on aws 
Users cannot be joined with the on premise AD







Aws iam identity center 

It is a successor of single sign on which allows the users to login on all the resources  which the user has access to once he signs in on one account. 

Identity provider is the build in identity store where data is stored of the users or also can be connected to third part store such as active directory. Okta and onelogin ..etc


AWS Directory Service makes it easy for you to setup and run directories in the AWS cloud, or connect your AWS resources with an existing on-premises Microsoft Active Directory.
This was discussed in Lecture 236: Directory Services Overview


AWS Security Token Service (AWS STS) is a web service that enables you to request temporary, limited-privilege credentials for AWS Identity and Access Management (IAM) users or for users that you authenticate (federated users).


Amazon Cognito lets you add user sign-up, sign-in, and access control to your web and mobile apps quickly and easily.
This was discussed in Lecture 235: Cognito Overview


AWS IAM Identity Center is an AWS service that enables you to makes it easy to centrally manage access to multiple AWS accounts and business applications and provide users with single sign-on access to all their assigned accounts and applications from one place.



Amazon workspaces 

It is desktop as a service (DAAS) which provides windows or linux desktop  for those who don't want to access virtual desktops at on-premise

It is fast and scalable 
Data is integrated with kms 
i t has a pay as you go service with monthly or hourly basis 

Amazon appstream 2.0 
It is a desktop application streaming service 
Applications can be streamed on any device without acquiring infrastructure. 
 The application streamed from the web browser. 

Iot Core 
It stands for internet of things 
Iot core is used to connect iot devices with the aws cloud 
It allows users to  use aws services such as aws lambda, s3, sagemaker. 
It is serverless, scalable
Amazon elastic transcoder 

It is a service used to convert media files which are stored in s3 to files format required by the user. 
It is fast scalable and handle large amount of volume and sizes  
User needs to pay only for the duration it took to transcode


aws appsync 

It s service used to store and sync data across mobile and web apps 
It uses a graphql which is a technology of facebook
It is integrated with as lambda and dynamodb 

 aws amplify

It's a service that helps to develop and deploy full stack web and mobile applications for developers. 

Aws infrastructure composer

It is used to visualise design and build serverless application on aws 
It is used to deploy aws infrastructure code on aws with the need of an aws expert. 
Various services can be configured on how they interact with each other
It generates infrastructure as a code using cloud formation. 
Various cloud formation templates can be imported to visualise.


Aws device farm 
It is a real time app testing tool on android apps and web apps. 
It helps to find bugs in the apps and reverts back with logs, reports and screenshots. 


Aws backups 
It is a fully managed service to centrally manage and automate backups across aws services. 
It has on demand and scheduled backup options. 
It has a point in time recovery mode. 
Backups can be made across multiple regions and across multiple accounts. 
Data will be backed up in s3 buckets . 

Disaster recovery strategies 

Backup and restore is the cheapest data recovery option as the data is backed up in s3 and it's only charged when it is being restored. 

Pilot light 
The aws keeps a minimum version of the applications that are running in the cloud for eg ec2 and database . so when disaster occurs the backup runs in full capacity. 

Warm standy 
It's more expensive then pilot light and backup and restore as the full version of the application is backed up in the cloud with minimum size. So in case of disaster, the application  size needs to be increased for fully functioning. 

multi-size / hot size
The full applications are backed up at full size. So the cost is higher than the previous 3 strategies. 

Aws elastic disaster recovery (DRS)

It is complete backup of physical , virtual and cloud server into aws 
Eg critical databases. 
The servers are continuously backed up at the block level. 

Aws data-sync 
it s a service to transfer large amount of data from on premise to aws
The data can be synchronized to s3m efs and fsx 

The replication can be done on a weekly, hourly or daily basis. 
The replication is incremental once the first batch of data is uploaded

So to transfer the data data sync agent is executed on-premise which connects the on premise to the aws and then transfers the data to aws. 


Aws migration evaluator 
It's a tool that helps organizations to evaluate their on-premise resource and cloud costs. 
So if migrating to the cloud adds business value then migration is performed. 

Aws migration hub
 It is a central tool to assess, plan and track the migration process. 
It helps in the migrating process faster.
 
 It has a sub aws migration hub orchestrator which has pre-build templates which provides the updates and saves time

Fault injection simulators (FIS)
It is used to stress application to check for hidden  bugs and performance bottlenecks.

So using fis you need to select the resources and cause disruptions, need to monitor using cloudwatch. 

Aws step functions 

It is flowchart of lambda functions for visualizations 

Aws ground stations 
It controls satellite and access data from satellite 

User case 
Forcasting , land mapping 

Amazon pinpoint 
It is marketing service using sms 
Customer receives sms  from the aws 
It also shared transactional messages 
It also accepts replies 

Quiz
Amazon AppStream 2.0 is a fully managed non-persistent application and desktop streaming service that provides users instant access to their desktop applications from anywhere.


AWS Device Farm is an application testing service that lets you improve the quality of your web and mobile apps by testing them across an extensive range of desktop browsers and real mobile devices; without having to provision and manage any testing infrastructure.


AWS IoT Core lets you securely connect IoT devices to the AWS Cloud and other devices without the need to provision or manage servers.
This was discussed in Lecture 242: IoT Core Overview


AWS Backup is a centralized backup service that makes it easy and cost-effective for you to backup your application data across AWS services in the AWS Cloud. CloudEndure Disaster Recovery minimizes downtime and data loss by providing fast, reliable recovery into AWS of your physical, virtual, and cloud-based servers.
This was discussed in Lecture 248: AWS Backup Overview


AWS Backup is a centralized backup service that makes it easy and cost-effective for you to backup your application data across AWS services in the AWS Cloud. CloudEndure Disaster Recovery minimizes downtime and data loss by providing fast, reliable recovery into AWS of your physical, virtual, and cloud-based servers.
This was discussed in Lecture 248: AWS Backup Overview


Amazon WorkSpaces is a fully managed, secure cloud desktop service. You can use Amazon WorkSpaces to provision either Windows or Linux desktops in just a few minutes and quickly scale to provide thousands of desktops to workers across the globe.
This was discussed in Lecture 240: WorkSpaces Overview



Well guiding architectured principles  - generalguiding principals 
Should never assume capacity but should know the capacity. So this can be done using autoscalling 
Applications should be tested at production scale 
Improve through game days . like delete one ec2 instance in production to check if the failovers are working or not. 

Aws cloud design principles - design principles

Scalability : horizontal and vertical scaling 
Disposable resources : servers must be easily disposable and easily configured and data must be backed up before deletion at ease. 
Automations : making use of serverless applications , infrastructure as a service, auto scaling is a good practise .
Lossly coupling : breakdown applications into smaller loosely coupled either using sns or sqs but failure of one component should not affect the another. 

services , not servers
Think in terms of services and not servers 
 So efficient use of database and other serverless applications needs to be made and not just create servers. 

6 pillars of the well architectured frameworks are 
Operations excellence 
Security 
Reliability 
Performance efficiency 
Cost optimization 
Sustainability 

Operational excellence 

It includes the ability to run and monitor aws services to deliver business value and to continuously improve processes and procedures. 

 Design principles are 
Perform operations as a code : automate resources to perform repetitive tasks and avoid errors. 
High frequently, small changes : avoid large changes that are difficult to adapt
Refine operations change frequently : continuously improve performances. 
Anticipate failures : identify potential procedures of failures and test response
learn from mistakes 
User managed services : to reduce operational burden 



Security 
It is the ability to protect information, protect systems and assets while delivering business value through risk assessments and mitigation strategies. 

Design principles 
Implement a strong identity foundation : centralise privilege management and reduce the reliance on long term credentials 
 	Implement least privilege using access using iam 
Enable traceability : integrate logs and metrics with systems to automatically respond and take action.
Apply security at all layers : like edge locations , vpc, subnets , load balancers, ec2 instances , os , and applications 
Protect data in transit and data at rest: enable encryption, tokenisation and access control. 
Keep people away from data : reduce or eliminate  manual processing of data. 
Prepare for security events : run incident response simulators and automation tools to increase the speed of detection, investigation and recovery. 






3. Reliability

It is the ability of the system to recover from infrastructure or service  disruptions, dynamically create resources to meet demands, mitigate disruptions such as misconfigurations and or transit network issues. 

Design principles : 

Test recovery procedures : use automation to simulate failures or create scenarios that had caused failures previously. 
Automatically recover from failures : anticipate or remediate failures before they occur. 
Scale horizontally to increase aggregate system availability: distribute resources across multiple small groups to ensure they dont share common failure 
Stop guessing : maintain optimal level to satisfy the demand without over and under provisioning - u can use auto scalling 
Manage changes in automation ?: make changes to the infra using automation. 








Aws well architectured tool 
It is a tool to ensure we design a aws architecture within the aws 6 design principles 

Aws customer carbon footprint tool 
It is used to track review and forecast customer generated carbon emission from aws usage 
Aws cloud adoption framework  ( important for exams ) 

It helps in build and execute plans in for your digital transformation though innovative use of aws. 

Aws caf identifies specific organizational capabilities that underpin successful cloud transformation 
Thes six capabilities are 
Business 
People 
Governance 
Platform 
security 
operations 









 

Quiz
Auto Scaling in EC2 allows you to have the right number of instances to handle the application load. Auto Scaling in DynamoDB automatically adjusts read and write throughput capacity, in response to dynamically changing request volumes, with zero downtime. These are both examples of horizontal scaling.



The AWS Well-Architected Tool helps you review the state of your workloads and compares them to the latest AWS architectural best practices. It is based on the 6 pillars of the Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability). AWS Trusted Advisor is an online tool that provides you real time guidance to help you provision your resources following AWS best practices (Cost Optimization, Performance, Security, Fault Tolerance, and Service Limits).
This was discussed in Lecture 267: AWS Well-Architected Tool


The AWS Well-Architected Tool helps you review the state of your workloads and compares them to the latest AWS architectural best practices. It is based on the 6 pillars of the Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability). AWS Trusted Advisor is an online tool that provides you real time guidance to help you provision your resources following AWS best practices (Cost Optimization, Performance, Security, Fault Tolerance, and Service Limits).
This was discussed in Lecture 267: AWS Well-Architected Tool


Performance Efficiency design principles include: democratize advanced technologies, go global in minutes, use serverless architecture, experiment more often, mechanical sympathy.


This is a distractor. This type of AWS Partner Network does not exist. It is made up with words related to the AWS Partner Network.


Testing recovery procedures, stopping guessing capacity, and managing changes in automation are design principles of Reliability. Performance Efficiency design principles include: democratize advanced technologies, go global in minutes, use serverless architecture, experiment more often, mechanical sympathy.


CloudFormation is a key service to Operational Excellence as it prepares, operates, and evolves, but also performs operations as code.
This was discussed in Lecture 261: Pillar 1: Operational Excellence


AWS Cost Explorer and AWS Trusted Advisor are Cost Optimization services examples. It also includes AWS Budgets, Cost and Usage Reports, etc.


The Security pillar includes the ability to protect information, systems, and assets while delivering business value through risk assessments and mitigation strategies.




