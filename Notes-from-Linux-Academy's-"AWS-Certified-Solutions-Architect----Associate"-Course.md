Taking this course
https://linuxacademy.com/amazon-web-services/training/course/name/aws-certified-solutions-architect-associate-level
It seems like it's mostly a high-level overview, which I think is a good fit for me because my background is in companies that operate their own hardware. I'm trying to update my skills to match the reality that very few companies do this, so I'm starting with this course to make sure I know a little bit about a lot of AWS.

## Section 1: Getting Started
### Prerequisites:
AWS recommends a year of AWS experience.
LA recommends:
- AWS account
- Introductory AWS knowledge
- Basic Linux skills

### Instructor:
Wayde Gilchrist

### Orion Papers
Linux Academy's interactive course manual. Heavy on diagrams -- solutions architects produce a lot of design diagrams. OP's diagrams are interactive, click to drill down into details.

#### Main components:
- Account and services layer
- Physical and networking layer
- "Well architected framework" section
- Appendix
- Bottom-right: zoom settings
- Bottom: tabs for sections

### About the Exam
~2 minutes per question, 1 minute recommended
65 questions, 130 minutes, $150
Multiple-choice:
- choose 1 answer of ?
- choose 2 correct answers of 5
Testing center
2 forms of ID
- DL & CC ok
- Empty pockets
- Logged into a PC. Agree to terms
- Pass/Fail at end of exam
Exam follows "Well-Architected Framework" design
- "how to take the exam" in appendix.

### What is a "solutions architect"?
Takes high-level requirements into architectural design that follows best practices (in AWS, "well-architected framework")
Be a resource for deployment and operations best practices
Must
- Design resilient architectures (highly available and/or fault-tolerant in the case of component failures)
- Understand caching, scalability, and elasticity to get performance
- Cost efficiency for compute and storage
- Security of app, data, and network layers
- Operational excellence


### What is the "Well-Architected Framework"?
AWS's best-practice recommendations for designing AWS architecture.
5 Pillars:
- Operational Excellence
- Reliability
- Security
- Performance Efficiency
- Cost Optimization

These are understood as questions you should ask when designing the architecture, for example:
- are there any SPOFs?
- who has access to critical data?
- what kind of security requirements must we meet?

### Course Features and Tools
- Course scheduler -- make a calendar & due dates
- Hands-On Labs
- Practice Exams -- quizzes and final
- Flashcards
- Community -- forums

### We're on a low budget:
Use AWS widget in Billing console to track & predict overage of free-tier. Set up alerts for overages or predicted overages. If you spin up a lot of things at once, you might go over budget before AWS can notify you.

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


## Section 2, Settings and Account Management
### Logins
There are two types of AWS login:

- email address (root)
- username (IAM)

The root account is the creator of the AWS account, always has full privileges, and is very dangerous. IAM accounts can have privileges set to the lowest access needed. IAM is much safer for anything that doesn't require root. Create an IAM user to work with.

Set up multi-factor authentication, most people will just use software authenticator but hardware is available.

### Resource groups
Collections of resources can be ID'd and tagged to indicate they are part of a group. Groups can be used to distinguish things like:

- which project is this resource part of?
- which env does this resource belong to? test? prod?
- etc.

Use pins to "bookmark" frequently used services in AWS console.

If you are in a region-scoped service, the console will show resources for that region. Some services, like IAM, are global, and don't do this. But if resources appear to be "missing" this could be the culprit.

### Support Center
Support Center has links to:

- help tickets
- outage reports
- AWS forums
- AWS docs
- AWS training
- "other resources"

### IAM: Identity and Access Management
#### IAM Essentials

IAM is the key AWS  service for security. It allows you to manage access to 
your AWS resources and services.

IAM has a few main types of entity: 

- user
- group
- role

All permissions default to "deny", so in order to allow any of these entities to do anything, you need to explicity grant permissions to do so. Permissions are defined in a permission policy, which you attach to the IAM entity.y need.

Beyond access via login, access can also be via the CLI or SDK. Remember that all three are just wrapping API calls. CLI & SDK calls must be authenticated and signed using access keys or IAM API keys, which are in turn associated with an IAM role & permission policy. When these requests are received, AWS verifies that they are valid keys, checks that they are allowed the requested action, then grants or denies the request.

Pro tip? Create an alias for your IAM sign-in link, which is easier to remember

##### Security basics:
- Never associate an access key with your root account
- Multi-factor authentication should be on for root
- Enforce a strong password policy in settings
- Don't share IAM user credentials. IAM is free so there's no benefit to this risk

##### More IAM trivia:
- IAM is globally scoped - permissions transcend AWS regions
- Permission policies allow conditionals for things like region

#### IAM Permissions Policies
Permission policies are used to grant & deny access to IAM users, groups, and roles. IAM policies are JSON documents containing "Effect", "Action", and "Resource" statements. Effects can be "allow" or "deny". You can use wildcards to allow or deny all, but allow all usually only makes sense in the admin account.

Users, groups, and roles can have multiple policies. Allow statements are cumulative, but a deny statement in one policy will take precedence across all policies.

AWS has a library of pre-built policy templates, which are probably the best choice until you need something more sophisticated. Your created policies will appear in the policy library under "Customer Managed Policies."

##### Policy syntax
ARN: Amazon Resource Name
for s3:
"arn:aws:<service_name>"
For services other than s3, same plus acc't id, region, name of resource.
Users have ARNs too, but because IAM is global, no region.


#### IAM Users
When adding users, don't use email -- email addresses are for root accounts.

Users can have "inline" permissions, separate from those defined in a policy.
So for example you'd like to allow a dev access to logs in an S3 bucket, you could just do it inline.

However inline permissions aren't really a good long-term solution. If an entity needs a permission you should make is part of a policy that's attached to them.

Access keys are helpful but must be rotated manually. They don't expire on their own. They can be pretty dangerous if they get committed to a public repo or stored on an EC2 instance.

#### IAM Groups

Managing lots of individual permission policies for lots of users is both unfun and dangerous. Instead, use IAM groups to control permissions for groups of users. That way when someone from the "dev" group moves to the "qa" group, you only have to assign them to the new group.

As always group permissions should be determined according to the principle of least privilege.

#### IAM Roles

IAM also has "roles". Roles can be used to:

##### Grant an app access to AWS resources
Associate application with a role. The role's attached permission policy now defines permissions for the app.

##### Enable cross-account access
Let a security consultant access your AWS account to review it, for example.

##### Why roles?
Permission policies associated with users and groups are permanent. A role is temporary, so you don't risk long-term credentials getting compromised. Associating with a role gives you temporary access to the permissions, which will expire in 0.25 - 12 hours depending on settings.

AWS Services like EC2 and Lambda can assume roles, as can users, federated users, IAM users, IAM groups, and other IAM roles :inception:

##### Roles have two parts
Permission policy: what can this role access?
Trust policy: which entities can have this role?

Your IAM account must have the correct permissions in order to pass a role to an instance, i.e. no passing elite haxx privileges from your scrub user in order to escalate.

Once you've passed a role to the instance, the instance will find the metadata it needs to make the permitted API calls. EC2 instances will maintain privileges until they spin down, by using the metadata service to rotate credentials.

Roles are based on who will use them. A role to be used by Lambda is different than a role to be used by your security auditor's account.
You can basically "view AWS as" the role-granted account.


#### IAM API keys

IAM API Keys allow programmatic access to API endpoints for AWS services. They're a 2-part text block, access key id + secret access key. API keys prove that someone with access made the request and has the correct permissions.

##### Gotchas:
- The secret access key is only available when you create the key, so you need to save it.
- IAM users' access keys are permanent and don't expire. To get expiring keys, use roles.

#### STS
Roles also use access keys, but unlike these, they are created by STS (Security Token Service), which generates temporary access keys. These are configured to expire after 0.25-36 hours. They can be refreshed.

STS responds with:
- access key
- session token
- expiration timestamp

##### STS API calls:
- AssumeRole: Assume a role, replacing your existing permissions with the role's.
- AssumeRoleWithWebIdentity: Assume a role after federating with web-based identity provider (FB, Google, any OpenID Connect-compatible provider)
- AssumeRoleWithSAML: Assume a role after federating with a SAML 2.0-compatible enterprise identity broker.
- GetFederationToken: Use this call for getting access to AWS, while maintaining your permissions scheme with a third-party broker. This relies on having an IAM user with broad permissions, and using the third-party broker to narrow down permissions.
- GetSessionToken: You have permanent creds, but you don't trust your environment, so use this to get a temporary instance of your creds that's less dangerous if your untrusted env bites you.

Role ops: max 12 hours.
Token ops: max 36 hours.

EC2's metadata service handles the STS calls needed to keep refreshing credentials.

#TODO:
### Identity Federation
If you work for a large company with a lot of people, you probably already have a third-party identity broker like active directory. Why repeat permissions work that you've already done there?

Instead use IAM roles to handle this. Remember to set a strong password policy.

#### Workflow Examples:

##### On-premise ID broker

Client logs into ID broker which checks its ID store. ID broker makes a call to STS to get credentials, using one of the methods above, and sends creds to client. Client can now access AWS resources. Probably requires writing some glue code.

##### SAML
SAML: Security Assertion Markup Language, open standard of authentication and authorization data between two parties. AWS is SAML 2.0 compatible. In this example the SAML-compatible ID broker is Active Directory.

User enters AD credentials on a webpage. Active Directory authenticates them and generates a SAML assertion to send to the client. The client posts the SAML assertion to AWS signin. AWS returns a response which redirects the client to the AWS console.

##### Web Identity ("Log in with...")
Requires an Open ID Connect-compatible provider like Facebook, Google, etc. Mostly used in mobile or web applications.

Generate a sign-in application on the OIDC provider's platform. Show user a "Sign in with..." button which redirects them to the platform, where they can log in and be authenticated. Once they are authenticated, make an STS call using AssumeRoleWithWebIdentity.

AWS Cognito is a service that simplifies this process.

### AWS Organizations
Organizations act like sub-accounts within an organization. Allows you to have finer-grained control of spending allowed, access, etc.

Service control policies: similar to IAM policies. But they override IAM policies, in order to do things like "don't let developers touch prod," etc.

The root account can apply service control policies at the account or organization level.

Organizations can have consolidated billing so that all account bills can roll up to the account level.





