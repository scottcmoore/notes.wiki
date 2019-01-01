# AWS Access Management
## Interacting with AWS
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

## IAM: Identity and Access Management
### IAM Essentials

IAM is the key AWS  service for security. It allows you to manage access to 
your AWS resources and services.

IAM has a few main types of entity: 

- user
- group
- role

All permissions default to "deny", so in order to allow any of these entities to do anything, you need to explicity grant permissions to do so. Permissions are defined in a permission policy, which you attach to the IAM entity.y need.

Beyond access via login, access can also be via the CLI or SDK. Remember that all three are just wrapping API calls. CLI & SDK calls must be authenticated and signed using access keys or IAM API keys, which are in turn associated with an IAM role & permission policy. When these requests are received, AWS verifies that they are valid keys, checks that they are allowed the requested action, then grants or denies the request.

Pro tip? Create an alias for your IAM sign-in link, which is easier to remember

#### Security basics:
- Never associate an access key with your root account
- Multi-factor authentication should be on for root
- Enforce a strong password policy in settings
- Don't share IAM user credentials. IAM is free so there's no benefit to this risk

#### More IAM trivia:
- IAM is globally scoped - permissions transcend AWS regions
- Permission policies allow conditionals for things like region

### IAM Permissions Policies
Permission policies are used to grant & deny access to IAM users, groups, and roles. IAM policies are JSON documents containing "Effect", "Action", and "Resource" statements. Effects can be "allow" or "deny". You can use wildcards to allow or deny all, but allow all usually only makes sense in the admin account.

Users, groups, and roles can have multiple policies. Allow statements are cumulative, but a deny statement in one policy will take precedence across all policies.

AWS has a library of pre-built policy templates, which are probably the best choice until you need something more sophisticated. Your created policies will appear in the policy library under "Customer Managed Policies."

#### Policy syntax
ARN: Amazon Resource Name
for s3:
"arn:aws:<service_name>"
For services other than s3, same plus acc't id, region, name of resource.
Users have ARNs too, but because IAM is global, no region.


### IAM Users
When adding users, don't use email -- email addresses are for root accounts.

Users can have "inline" permissions, separate from those defined in a policy.
So for example you'd like to allow a dev access to logs in an S3 bucket, you could just do it inline.

However inline permissions aren't really a good long-term solution. If an entity needs a permission you should make is part of a policy that's attached to them.

Access keys are helpful but must be rotated manually. They don't expire on their own. They can be pretty dangerous if they get committed to a public repo or stored on an EC2 instance.

### IAM Groups

Managing lots of individual permission policies for lots of users is both unfun and dangerous. Instead, use IAM groups to control permissions for groups of users. That way when someone from the "dev" group moves to the "qa" group, you only have to assign them to the new group.

As always group permissions should be determined according to the principle of least privilege.

### IAM Roles

IAM also has "roles". Roles can be used to:

#### Grant an app access to AWS resources
Associate application with a role. The role's attached permission policy now defines permissions for the app.

#### Enable cross-account access
Let a security consultant access your AWS account to review it, for example.

#### Why roles?
Permission policies associated with users and groups are permanent. A role is temporary, so you don't risk long-term credentials getting compromised. Associating with a role gives you temporary access to the permissions, which will expire in 0.25 - 12 hours depending on settings.

AWS Services like EC2 and Lambda can assume roles, as can users, federated users, IAM users, IAM groups, and other IAM roles :inception:

#### Roles have two parts
Permission policy: what can this role access?
Trust policy: which entities can have this role?

Your IAM account must have the correct permissions in order to pass a role to an instance, i.e. no passing elite haxx privileges from your scrub user in order to escalate.

Once you've passed a role to the instance, the instance will find the metadata it needs to make the permitted API calls. EC2 instances will maintain privileges until they spin down, by using the metadata service to rotate credentials.

Roles are based on who will use them. A role to be used by Lambda is different than a role to be used by your security auditor's account.
You can basically "view AWS as" the role-granted account.

### IAM API keys

IAM API Keys allow programmatic access to API endpoints for AWS services. They're a 2-part text block, access key id + secret access key. API keys prove that someone with access made the request and has the correct permissions.

#### Gotchas:
- The secret access key is only available when you create the key, so you need to save it.
- IAM users' access keys are permanent and don't expire. To get expiring keys, use roles.

### STS
Roles also use access keys, but unlike these, they are created by STS (Security Token Service), which generates temporary access keys. These are configured to expire after 0.25-36 hours. They can be refreshed.

STS responds with:

- access key
- session token
- expiration timestamp

#### STS API calls:
- AssumeRole: Assume a role, replacing your existing permissions with the role's.
- AssumeRoleWithWebIdentity: Assume a role after federating with web-based identity provider (FB, Google, any OpenID Connect-compatible provider)
- AssumeRoleWithSAML: Assume a role after federating with a SAML 2.0-compatible enterprise identity broker.
- GetFederationToken: Use this call for getting access to AWS, while maintaining your permissions scheme with a third-party broker. This relies on having an IAM user with broad permissions, and using the third-party broker to narrow down permissions.
- GetSessionToken: You have permanent creds, but you don't trust your environment, so use this to get a temporary instance of your creds that's less dangerous if your untrusted env bites you.

Role ops: max 12 hours.
Token ops: max 36 hours.

EC2's metadata service handles the STS calls needed to keep refreshing credentials.

### Identity Federation
If you work for a large company with a lot of people, you probably already have a third-party identity broker like active directory. Why repeat permissions work that you've already done there?

Instead use IAM roles to handle this. Remember to set a strong password policy.

#### Workflow Examples:

###### On-premise ID broker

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