### Recommendation:
XXX should utilize AWS Organizations. AWS Organizations will allow the DTB to place permission guardrails on existing or newly created accounts and establish controls that all IAM principals 
(users and roles) adhere to. 
As XXX is starting to grow out their footprint within AWS, Mandiant recommends using a top-down approach by implementing AWS Organizations Service Control Policies (SCPs) to provide centralize 
control over the maximum available permissions for all AWS accounts in the organization, allowing DTB to ensure their accounts stay within access control guidelines. The benefit of using Service 
Control Policies will allow DTB to define guardrails at the AWS account level, rather than at the IAM role or user level. SCPs should be implemented in the Organizations master account. The first recommended Service Control Policy would be to restrict services that are not being currently utilized to prevent unknown privilege escalation methods. To see what services that are not being utilized across all AWS accounts, DTB will have to log into the master account and review the “service-last-accessed” information for each underlying Organizational Unit (AWS accounts). 
Note: Enabling the SCP policy type does not set any permission guardrails for your organization unless DTB start attaching SCPs to accounts and OUs in the organization.

**To view service-last-accessed information:** 
1. Sign into the AWS Management Console using Organizations master account credentials 
and open the IAM console at https://console.aws.amazon.com/iam/.
2. In the navigation pane below the Access reports section, choose Organization activity.
3. On the Organization activity page, choose Root.
4. On the Details and activity tab, view the Service access report section. The data includes a list of services that are allowed by the policies that are attached directly to the root. The data shows from which account the service was last accessed and when. 
For more details about which principal accessed the service, sign in as an administrator in that account and view the IAM service last accessed data.

Once this is completed, DTB can create a SCP like the following in Figure 1. 

{
"Version": "2012-10-17",
"Statement": [
{
"Sid": "Statement1",
"Effect": "Deny",
"Action": [
"amplify:*",
"artifact:*",
"kendra:*",
"mobileanalytics:*"
],
"Resource": [
"*",
"*",
"*",
"*"
]
}
]
}

Note: DTB will have to select each AWS service and deny ‘*’ for specified resource. 
The following examples below are SCPs that can be implemented across all accounts:

**Prevent Users from Disabling AWS CloudTrail**
This SCP prevents users or roles in any affected account from disabling a CloudTrail log, either directly as a command or through the console.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Deny",
 "Action": "cloudtrail:StopLogging",
 "Resource": "*"
}
 ]
}

**Prevent Users from Disabling Amazon CloudWatch or Altering Its Configuration**

A lower-level CloudWatch operator needs to monitor dashboards and alarms but must not be able to delete or change any dashboard or alarm that senior people might put into place. This SCP prevents users or roles in any affected account from running any of the CloudWatch commands that could delete or change the accounts dashboards or alarms.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Deny",
 "Action": [
 "cloudwatch:DeleteAlarms",
 "cloudwatch:DeleteDashboards",
 "cloudwatch:DisableAlarmActions",
 "cloudwatch:PutDashboard",
 "cloudwatch:PutMetricAlarm",
 "cloudwatch:SetAlarmState"
 ],
 "Resource": "*"
 }
 ]
}

**Prevent Users from Deleting Amazon VPC Flow Logs**

This SCP prevents users or roles in any affected account from deleting Amazon EC2 flow logs or CloudWatch log groups or log streams.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Deny",
 "Action": [
 "ec2:DeleteFlowLogs",
 "logs:DeleteLogGroup",
 "logs:DeleteLogStream"
 ],
 "Resource": "*"
 }
 ]
}

**Prevent Users from Disabling AWS Config or Changing Its Rules**

This SCP prevents users or roles in any affected account from running AWS Config operations that could disable AWS Config or alter its rules or triggers.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Deny",
 "Action": [
 "config:DeleteConfigRule",
 "config:DeleteConfigurationRecorder",
 "config:DeleteDeliveryChannel",
 "config:StopConfigurationRecorder"
 ],
 "Resource": "*"
 }
 ]

**Prevent Any VPC That Doesn't Already Have Internet Access from Getting It**

This SCP prevents users or roles in any affected account from changing the configuration of Amazon EC2 virtual private clouds (VPCs) to grant them direct access to the internet. It doesn't 
block existing direct access or any access that routes through DTB’s on-premises network environment.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Deny",
 "Action": [
 "ec2:AttachInternetGateway",
 "ec2:CreateInternetGateway",
 "ec2:CreateEgressOnlyInternetGateway",
 "ec2:CreateVpcPeeringConnection",
 "ec2:AcceptVpcPeeringConnection",
 "globalaccelerator:Create*",
 "globalaccelerator:Update*"
 ],
 "Resource": "*"
 }
 ]
}

**Denies Access to AWS Based on the Requested Region**

This SCP denies access to any operations outside of the eu-central-1 and eu-west-1 Regions, except for actions in the listed services. To use this SCP, replace the italicized text in the example policy with DTB’s information

{
 "Version": "2012-10-17",
 "Statement": [
 {
"Sid": "DenyAllOutsideEU",
 "Effect": "Deny",
 "NotAction": [
 "iam:*",
 "organizations:*",
 "route53:*",
 "budgets:*",
 "waf:*",
 "cloudfront:*",
 "globalaccelerator:*",
 "importexport:*",
 "support:*"
 ],
 "Resource": "*",
 "Condition": {
 "StringNotEquals": {
 "aws:RequestedRegion": [
 "eu-central-1",
 "eu-west-1"
 ]
 }
 }
 }
 ]
}

**Prevent IAM Principals from Making Certain Changes**

This SCP restricts IAM principals in accounts from making changes to a common administrative IAM role created in all accounts in the organization.

{ 
 "Version": "2012-10-17",
 "Statement": [
 {
"Sid": "DenyAccessToASpecificRole",
 "Effect": "Deny",
 "Action": [
 "iam:AttachRolePolicy",
 "iam:DeleteRole",
 "iam:DeleteRolePermissionsBoundary",
 "iam:DeleteRolePolicy",
 "iam:DetachRolePolicy",
 "iam:PutRolePermissionsBoundary",
 "iam:PutRolePolicy",
 "iam:UpdateAssumeRolePolicy",
 "iam:UpdateRole",
 "iam:UpdateRoleDescription"
 ],
 "Resource": [
 "arn:aws:iam::*:role/role-to-deny"
 ]
 }
 ]
}

**Prevent IAM Principals from Making Certain Changes, with Exceptions for Admins**

This SCP builds on the previous example to make an exception for administrators. It prevents IAM principals in accounts from making changes to a common administrative IAM role created in all accounts in the organization except for administrators using a specified role.

{ 
 "Version": "2012-10-17",
 "Statement": [
 {
 "Sid": "DenyAccessWithException",
 "Effect": "Deny",
 "Action": [
 "iam:AttachRolePolicy",
 "iam:DeleteRole",
"iam:DeleteRolePermissionsBoundary",
 "iam:DeleteRolePolicy",
 "iam:DetachRolePolicy",
 "iam:PutRolePermissionsBoundary",
 "iam:PutRolePolicy",
 "iam:UpdateAssumeRolePolicy",
 "iam:UpdateRole",
 "iam:UpdateRoleDescription"
 ],
 "Resource": [
 "arn:aws:iam::*:role/role-to-deny"
 ],
 "Condition": {
 "StringNotLike": {
 "aws:PrincipalARN":"arn:aws:iam::*:role/role-to-allow"
 }
 }
 }
 ]
}

**Require Encryption on Amazon S3 Buckets**

This SCP requires that principals use AES256 encryption when writing to Amazon S3 buckets.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Sid": "DenyIncorrectEncryptionHeader",
 "Effect": "Deny",
 "Action": "s3:PutObject",
 "Resource": "*",
 "Condition": {
"StringNotEquals": {
 "s3:x-amz-server-side-encryption": "AES256"
 }
 }
 },
 {
 "Sid": "DenyUnEncryptedObjectUploads",
 "Effect": "Deny",
 "Action": "s3:PutObject",
 "Resource": "*",
 "Condition": {
 "Null": {
 "s3:x-amz-server-side-encryption": true
 }
 }
 }
 ]
}

**Require Amazon EC2 Instances to Use a Specific Type**

With this SCP, any instance launches not using the t2.micro instance type are denied.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Sid": "RequireMicroInstanceType",
 "Effect": "Deny",
 "Action": "ec2:RunInstances",
 "Resource": "arn:aws:ec2:*:*:instance/*",
 "Condition": {
 "StringNotEquals":{ 
 "ec2:InstanceType":"t2.micro"
 }
}
 }
 ]
}

**Require MFA to Stop an Amazon EC2 Instance**

Use an SCP like the following to require that multi-factor authentication (MFA) is enabled before a principal or root user can stop an Amazon EC2 instance.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Sid": "DenyStopAndTerminateWhenMFAIsNotPresent",
 "Effect": "Deny",
 "Action": [
 "ec2:StopInstances",
 "ec2:TerminateInstances"
 ],
 "Resource": "*",
 "Condition": {"BoolIfExists": {"aws:MultiFactorAuthPresent": false}}
 }
 ]
} 

**Restrict Access to Amazon EC2 for Root User**

The following policy restricts all access to Amazon EC2 actions for the root user in an account. If DTB want to prevent their accounts from using root credentials in specific ways, add specific actions to this policy.

{
 "Version": "2012-10-17",
 "Statement": [
 {
"Sid": "RestrictEC2ForRoot",
 "Effect": "Deny",
 "Action": [
 "ec2:*"
 ],
 "Resource": [
 "*"
 ],
 "Condition": {
 "StringLike": {
 "aws:PrincipalArn": [
 "arn:aws:iam::*:root"
 ]
 }
 }
 }
 ]
}

**Require a Tag Upon Resource Creation**
The following SCP prevents account principals from creating certain resource types without the specified tags.

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Sid": "DenyCreateSecretWithNoProjectTag",
 "Effect": "Deny",
 "Action": "secretsmanager:CreateSecret",
 "Resource": "*",
 "Condition": {
 "Null": {
 "aws:RequestTag/Project": "true"
}
 }
 },
 {
 "Sid": "DenyRunInstanceWithNoProjectTag",
 "Effect": "Deny",
 "Action": "ec2:RunInstances",
 "Resource": [
 "arn:aws:ec2:*:*:instance/*",
 "arn:aws:ec2:*:*:volume/*"
 ],
 "Condition": {
 "Null": {
 "aws:RequestTag/Project": "true"
 }
 }
 },
 {
 "Sid": "DenyCreateSecretWithNoCostCenterTag",
 "Effect": "Deny",
 "Action": "secretsmanager:CreateSecret",
 "Resource": "*",
 "Condition": {
 "Null": {
 "aws:RequestTag/CostCenter": "true"
 }
 }
 },
 {
 "Sid": "DenyRunInstanceWithNoCostCenterTag",
 "Effect": "Deny",
 "Action": "ec2:RunInstances",
 "Resource": [
 "arn:aws:ec2:*:*:instance/*",
 "arn:aws:ec2:*:*:volume/*"
],
 "Condition": {
 "Null": {
 "aws:RequestTag/CostCenter": "true"
 }
 }
 }
 ]
}

Using AWS Organizations will enhance the overall security posture of the DTB’s AWS environment. Organizations will also be a great benefit to implement security controls on any existing or newly created AWS accounts as DTB scales out their AWS footprint. 
For more information on AWS organizations, reference the following link: 
https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html
For a reference of sample AWS SCPs, refer to the following link:
https://github.com/aws-samples/service-control-policy-examples
