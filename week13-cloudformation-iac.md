
# Week 13 – CloudFormation and Infrastructure as Code

## Ticket Summary

- Ticket: TKT-2026-0013
- Client: Bright Path Services
- Role: Cloud Operations Intern
- Queue: Cloud Operations
- Subject: Failed CloudFormation Deployment and Infrastructure Automation

HarborTech needs to reproduce the Bright Path Services infrastructure across twenty client accounts. The initial CloudFormation deployment failed during EC2 instance creation, causing the stack to roll back. My responsibility was to investigate the failure, identify the root cause, and demonstrate a repeatable correction through the AWS Academy Module 11 lab.

## Investigation 1 – Failure Evidence

The provided Bright Path Services deployment record showed the following:

- Stack name: bps-web-dev
- Deployment Region: us-west-2
- Previous successful deployment Region: us-east-1
- Failed logical resource: WebServer
- Failure timestamp: 14:21:54
- Status: CREATE_FAILED
- Error code: InvalidAMIID.NotFound
- Final stack status: ROLLBACK_COMPLETE

The ImageId property referenced the WebAmiId parameter, which contained an invalid AMI identifier.

CloudFormation successfully created the security group before attempting to deploy the EC2 instance. The subsequent deletion of the security group was a consequence of the rollback, not the original failure.

## Investigation 2 – Root Cause Classification

The failure was classified as a parameter value failure rather than a template structure failure.

AMI identifiers are Region-specific. The difference between the previous and current deployment Regions was a possible contributing factor, although the evidence did not establish that changing the Region alone would resolve the failure.

An additional security concern was identified in the security group configuration, which permitted inbound HTTP traffic from all IPv4 addresses. This configuration was not responsible for the deployment failure.

The provided Bright Path template was reviewed as evidence and was not deployed.

## Investigation 3 – AWS Academy Deployment

I completed Module 11: Lab 8 – Automation with CloudFormation using my AWS Academy Learner Lab.

### Initial Deployment

- Stack name: Lab
- Region: us-east-1
- Deployment started: 11:10:31 CST
- Deployment completed: 11:11:05 CST
- Final status: CREATE_COMPLETE
- Resources created: 8

### Logical-to-Physical Resource Mapping

| Logical ID | Physical ID |
|---|---|
| LabVPC | vpc-0760baa8911e86262 |
| AppSecurityGroup | sg-046e737ec8f5ac91b |
| PublicSubnet | subnet-00f32e2fccbe62d3e |
| IGW | igw-00692c35f7c172949 |

### Observed Resource Completion Order

| Resource | Completion Time |
|---|---|
| LabVPC | 11:10:49 |
| IGW | 11:10:52 |
| PublicSubnet | 11:10:54 |
| VPCtoIGWConnection | 11:10:55 |
| AppSecurityGroup | 11:10:59 |
| PublicRouteTable | 11:11:01 |
| PublicRoute | 11:11:03 |
| PublicRouteTableAssociation | 11:11:04 |

The results matched my prediction that CloudFormation would create dependent resources in the appropriate order while allowing independent resources to be created in parallel.

### S3 Stack Update

I modified the template to include an Amazon S3 bucket.

```yaml
LabBucket:
  Type: AWS::S3::Bucket
```

The update began at 11:19:31. LabBucket reached CREATE_COMPLETE at 11:19:50, and the stack reached UPDATE_COMPLETE at 11:19:52.

The existing network infrastructure did not need to be recreated.

## Investigation 4 – Controlled Failure and Correction

I intentionally introduced an invalid AMI identifier into the AppServer resource.

```yaml
ImageId: ami-00000000000000000
```

### Observed Failure Evidence

- Logical resource: AppServer
- Timestamp: 11:26:36 CST
- Status: CREATE_FAILED
- Service: EC2
- HTTP status code: 400
- Handler error code: InvalidRequest

The EC2 service rejected the invalid image identifier, causing CloudFormation to initiate an update rollback.

### Source Correction

I corrected the ImageId property to reference an AWS Systems Manager Parameter Store parameter.

```yaml
AmazonLinuxAMIID:
  Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
  Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2
```

The corrected resource property was:

```yaml
ImageId: !Ref AmazonLinuxAMIID
```

This approach allows CloudFormation to resolve the specified Amazon Linux AMI in the deployment Region instead of relying on a hardcoded AMI identifier.

### Validation Limitation

I attempted to use AWS CloudShell to validate the corrected template. However, CloudShell returned an environment creation error indicating possible insufficient permissions or an unavailable environment.

I continued through the CloudFormation console. CLI template validation could not be completed, but the corrected template was accepted and successfully deployed through the console.

### Correction Verification

| Event | Timestamp |
|---|---|
| UPDATE_IN_PROGRESS | 11:32:53 |
| AppServer CREATE_IN_PROGRESS | 11:32:57 |
| AppServer CREATE_COMPLETE | 11:33:12 |
| UPDATE_COMPLETE | 11:33:15 |

The successful deployment confirmed that correcting the ImageId property resolved the controlled failure.

The final stack contained ten successfully created resources, including the S3 bucket and EC2 instance.

## Investigation 5 – Resource Cleanup

After verifying the corrected deployment, I deleted the Lab stack through CloudFormation.

The stack appeared under the Deleted filter with the status DELETE_COMPLETE.

This demonstrated that CloudFormation can manage infrastructure deployment, modification, and removal through a centralized source definition.

## Governance and Repeatability

The governance standards discussed in Week 12 can be incorporated into CloudFormation templates.

| Governance Requirement | CloudFormation Element |
|---|---|
| Resource ownership | Owner parameter and resource tag |
| Environment classification | Environment parameter, AllowedValues, and tag |
| Business purpose | Purpose parameter and resource tag |

Defining these requirements in a template improves consistency and reduces reliance on manual configuration.

However, administrators must still verify ownership, business requirements, and the accuracy of supplied parameter values.

## Twenty-Account Deployment Recommendation

CloudFormation can reduce configuration inconsistencies and manual deployment errors across twenty client accounts.

However, differences in IAM permissions, service quotas, regional availability, and account configurations may still cause deployment failures.

I recommend maintaining version-controlled templates, validating changes, reviewing change sets, testing deployments in a designated account, and deploying to the remaining accounts in controlled batches.

CloudFormation StackSets could support centralized multi-account and multi-Region deployments.

## Connection to Virtualization

Amazon EC2 uses virtualization to provide compute resources without requiring administrators to configure physical servers.

CloudFormation extends this concept by automating the provisioning of virtual machines, virtual networks, security groups, and associated cloud resources through Infrastructure as Code.

An AMI provides the operating system image used to launch a virtual EC2 instance. An invalid AMI identifier prevents the virtual machine from being provisioned.

Together, virtualization and Infrastructure as Code allow organizations to reproduce infrastructure consistently without manually configuring physical hardware or individual cloud resources.

## Escalation and Limits of Authority

As a Cloud Operations Intern, my responsibilities include investigating failures, collecting evidence, testing corrections in an authorized lab environment, and recommending improvements.

Production deployments, organization-wide governance enforcement, IAM changes, and resource termination in client accounts require approval from the appropriate authority.

A successful lab deployment does not independently authorize deployment across production client accounts.

## Lessons Learned

- A structurally valid template can still fail during deployment.
- Stack events identify the original failure more accurately than the final rollback status.
- CloudFormation automatically manages resource dependencies.
- SSM Parameter Store can reduce reliance on hardcoded AMI identifiers.
- Corrections should be applied to the source template rather than only to live resources.
- Infrastructure as Code improves consistency but does not eliminate operational risk.
- Documenting actual evidence and limitations is essential for reliable cloud operations.

## Professional Vocabulary

| Term | Definition |
|---|---|
| Infrastructure as Code | Managing infrastructure through machine-readable definitions. |
| CloudFormation Template | A YAML or JSON definition of AWS infrastructure. |
| Stack | A collection of resources managed as a single unit. |
| Logical ID | A resource identifier defined inside a template. |
| Physical ID | The actual identifier assigned to a deployed resource by AWS. |
| Rollback | Returning infrastructure toward its previous state after a failed operation. |
| Parameter | An input value used by a CloudFormation template. |
| Change Set | A preview of proposed infrastructure changes. |
| AMI | An Amazon Machine Image used to launch EC2 instances. |
| StackSets | A CloudFormation capability for managing stacks across multiple accounts and Regions. |
