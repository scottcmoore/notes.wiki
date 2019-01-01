# AWS Structure and Organization
## AWS Account and Physical Organization
### Account & Services layer
#### Interacting with AWS
How can we interact with AWS to perform actions like:

- launching a VM?
- launching a DB?
- storing some data?

There are three methods:

- CLI
- Console
- SDK

They all ultimately wrap API calls. This course just uses the console which is normal for solutions architects; systems operations folks who are doing more automation and scripting will probably tend towards the CLI; developers interacting with AWS from within applications will probably use the SDK.

##### Console & Permissions
The initial console login is the root user and very dangerous. Use IAM to restrict permissions for greater safety. For example, you might want to reduce permissions for production vs development environments.

IAM can also be used to set up cross-account access and temporarily elevated access. See IAM later.

Side note, AWS supports "Direct Connect" which allows private connections to AWS, rather than over the open internet.

### Physical & Networking Layer
Everything in AWS is split up by regions. You can try to pick a region close to your customers, or you can split across multiple regions.

#### What is an AWS region?
A region is a group of computing resources dedicated to, and located in, a certain geographical area. Each region contains 2 or more availability zones. AZs are isolated locations, 10+ miles apart. Running your applications in multiple AZs takes advantage of this to make your applications more highly available in case of disaster. AZs are connected with dedicated fiber optic connections, so traffic between AZs is fast.

There are 18 active regions and counting.

When picking a region, try to pick one close to your users to reduce latency. However other considerations can affect your region choice:

- Data sovereignty issues (esp. Europe)
- Not all features launch in every region at once
- Pricing can vary per-region based on local costs

#### What is an Edge Location?
When a user makes a request to AWS, it's initially sent to an Edge Location, which are groups of servers in major cities around the world. Edge locations aren't affiliated with AWS regions. They run two main services:

- Route53 (DNS Lookup)
- CloudFront (CDN). CloudFront includes several other services for security and acceleration:
  - AWS Shield (DDOS mitigation)
  - AWS Web App Firewall (App security)
  - Accelerates S3 uploads, Lambda functions, streaming, API gateway-- by running on edge then propagating back to origin/destination region

#### Regional Edge Caches
Not too sure I understand what/why this is yet...

- Edge location cache is limited
- CloudFront ejects stale cache contents
- REC stores this ejected content
- So... it's a cache for the cache? Need to come back to this at some point.


### Essential CSA Terminology
See Orion Papers appendix.

#### High Availability:
Describes a system that continues to remain available in the case of a component or systems failure. This implies that you have eliminated single points of failure, and have some redundancy built in -- for example, you are deployed across multiple AZs.

#### Fault Tolerance
Fault tolerance is a special case of high availability. Typically in the case of a service failing (AZ fails, for example), users are redirected to remaining services. As a result of the load concentrating on those remaining services, users may experience a degradation of service (slow page loads etc.).

A fault-tolerant system wouldn't exhibit this degradation of service; this can be achieved by over-provisioning such that in the case of failure, the remaining services are still sufficient to handle the load.

For example: with 2 AZs at 60%, 1 fails: you are now overtaxing your remaining AZ at 120%. 3 AZs in this case would be fault tolerant: the same load is 40% on 3, and when one fails, you are at 60% on 2. 

Fault tolerance usually involves extra cost -- is it justified?

#### Scalability:
Infrastructure resources can increase their capacity when load increases, and decrease it when load decreases. Scalability can be vertical or horizontal:

- vertical: Add more resources to your server (CPU, RAM), to increase its capacity.
- horizontal: Add more instances. This implies that you have some kind of load balancer.

#### Elasticity:
Elasticity is the ability of your system to automatically scale, and automatically handle changes in configuration. For example, does it automatically spin up more servers? Can ops tasks be automated, like updating a firewall rule to blacklist an IP? Because AWS is defined by software, it's much easier to script and automated, so it is much more elastic than typical on-prem hardware setups.

#### Cost efficiency
Your system should be as cheap as possible while still meeting business goals. One paradigm to avoid is over-provisioning. On-prem setups require it to handle peak loads, but AWS's elasticity makes this wasteful.

#### Security
Do you follow best practices from the well-architected framework? Do you implement security at every layer?


### Shared Security Responsibility Model & Attributes
Defines who is responsible for implementing security layers.

AWS is responsible for security **of** the cloud, for example:

- Physical datacenter access
- Patching host OS
- Monitoring & logging of AWS infra staff remote actions
- Decommissioning or replacing old or failed hardware

You are responsible for security **in** the cloud

- patching OS on VMs
- app security, RBAC & auth, sec groups, access control lists
- encrypting data in transit and at rest
- granting & denying perms according to principle of least privilege
- intrusion detection & prevention, AV, antiMalware
- AWS can't access in your instances, so they can't help you
