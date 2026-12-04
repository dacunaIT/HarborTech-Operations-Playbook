# Week 14 – Final Support Desk Practical: Build It. Break Nothing.

## Ticket Summary

- **Ticket Number:** TKT-2026-1412
- **Client:** Keystone Freight
- **Industry:** Regional Freight and Logistics
- **Affected System:** Fleet Asset Service
- **Reported By:** Omar Haddad, IT Manager
- **Priority:** P2
- **Student Tag:** acuna-d
- **AWS Region:** us-east-1
- **Defect Area:** Security
- **Resolution Status:** Configuration corrected; functional verification incomplete
- **Cleanup Status:** DELETE_COMPLETE

Keystone Freight reported that its website was accessible, but the expected fleet asset file was missing from its private S3 bucket. The environment was deployed using an AWS CloudFormation template that contained one intentional configuration defect.

My responsibility as a HarborTech cloud operations intern was to deploy the environment, reproduce the client's symptoms, identify the defective property, apply a controlled correction, and verify the results without disrupting existing functionality.

---

## Client Impact

The website remained accessible, but the missing asset prevented the client's intended support activities from proceeding.

Although the environment appeared healthy from the website's perspective, an important backend operation was failing. This could result in delayed support activities, additional administrative work, and reduced confidence in automated infrastructure deployments.

The incident demonstrated that successful website connectivity does not necessarily indicate that every component of an application is operating correctly.

---

## Environment Deployment

The original CloudFormation template, `ht-12-keystone-freight.yaml`, was deployed without modification.

| Parameter | Value |
|---|---|
| Stack Name | ht-acuna-d-final |
| Client Name | Keystone-Freight |
| Student Tag | acuna-d |
| Region | us-east-1 |
| Operating System | Amazon Linux 2023 |
| Deployment Status | CREATE_COMPLETE |

The environment consisted of:

- One Virtual Private Cloud (VPC).
- One public subnet and one private subnet.
- An internet gateway and associated routing resources.
- An EC2 security group.
- An EC2 instance hosting an Apache web server.
- A private S3 bucket intended to store client assets.

I monitored the CloudFormation Events tab and observed the creation of networking resources before the web server completed deployment.

All stack resources successfully reached CREATE_COMPLETE. However, this status only confirmed that AWS successfully provisioned the infrastructure. It did not confirm that the application's startup operations completed successfully.

---

## Commands Used

The following commands represent the primary investigation, correction, and verification activities performed during the practical. Resource variables are used in place of account-specific identifiers for public documentation.

### AWS Session Verification

```bash
aws sts get-caller-identity
```

Confirmed that my Learner Lab session was authenticated before deploying the environment.

### CloudFormation Stack Inspection

```bash
aws cloudformation describe-stacks --stack-name "$STACK" \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json
```

Verified the stack status and retrieved the deployed resource outputs.

```bash
aws cloudformation list-stack-resources \
  --stack-name "$STACK" \
  --output table
```

Identified the logical and physical resource IDs associated with the stack.

### EC2 Instance Investigation

```bash
aws ec2 describe-instances --filters "$FILTER" \
  --query 'Reservations[].Instances[].{Id:InstanceId,Subnet:SubnetId,Public:PublicIpAddress,Private:PrivateIpAddress,Profile:IamInstanceProfile.Arn,State:State.Name}'
```

Confirmed that the instance was running, had public and private IP addresses, and was missing its IAM instance profile.

### Website Connectivity Test

```bash
curl -I --max-time 10 "http://$PUBLIC_IP/"
```

Confirmed that the Apache web server was accessible and returned HTTP 200 OK.

### S3 Storage Investigation

```bash
aws s3 ls "s3://$BUCKET/" --recursive
```

Confirmed that the bucket listing returned no objects.

```bash
aws s3api get-public-access-block --bucket "$BUCKET"

aws s3api get-bucket-encryption --bucket "$BUCKET"
```

Verified that public access was blocked and server-side encryption was enabled.

### EC2 User Data Inspection

```bash
aws ec2 describe-instance-attribute \
  --instance-id "$INSTANCE" \
  --attribute userData \
  --query 'UserData.Value' \
  --output text | base64 --decode
```

Retrieved the startup script responsible for configuring Apache, creating the local catalog file, and attempting the S3 upload.

### IAM Instance Profile Investigation

```bash
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values="$INSTANCE" \
  --output json
```

Confirmed that no IAM instance profile was associated with the EC2 instance.

### Startup Log Investigation

```bash
aws ec2 get-console-output \
  --instance-id "$INSTANCE" \
  --latest \
  --query Output \
  --output text | tee 12-console-output.txt
```

```bash
grep -iE 'credential|accessdenied|upload|catalog|ssm|error' \
  12-console-output.txt
```

Retrieved and filtered startup logs to identify the reason the original S3 upload failed.

### IAM Correction

```bash
aws iam list-instance-profiles
```

Identified the available instance profiles within the Learner Lab.

```bash
aws ec2 associate-iam-instance-profile \
  --instance-id "$INSTANCE" \
  --iam-instance-profile Name=LabInstanceProfile \
  --region us-east-1
```

Associated the existing LabInstanceProfile with the affected EC2 instance.

### Systems Manager Verification

```bash
aws ssm describe-instance-information \
  --filters Key=InstanceIds,Values="$INSTANCE" \
  --output json
```

Checked whether the EC2 instance was registered with Systems Manager and available for a Session Manager connection.

---

## AWS Evidence Personally Verified

### Deployment and Resource Configuration

| Inspection | Observed Result |
|---|---|
| CloudFormation Stack | CREATE_COMPLETE |
| EC2 Instance State | Running |
| Public IPv4 Address | Assigned |
| Private IPv4 Address | Assigned |
| Website Response | HTTP/1.1 200 OK |
| Web Server | Apache/2.4.71 |
| S3 Bucket Contents | No objects returned |
| IAM Instance Profile | Initially missing |
| S3 Public Access Block | All four settings enabled |
| S3 Encryption | AES256 |

### Original IAM Configuration

The initial instance profile inspection returned:

```json
{
    "IamInstanceProfileAssociations": []
}
```

This confirmed that the EC2 instance had no associated IAM instance profile.

### Expected Application Behavior

The EC2 user data script contained an operation intended to upload the locally created catalog file to S3:

```bash
aws s3 cp /tmp/catalog.txt "s3://$BUCKET/catalog/catalog.txt"
```

The expected object was:

```text
catalog/catalog.txt
```

The startup script was responsible for both configuring the website and uploading the client asset. The website configuration completed successfully, but the S3 upload did not.

### Credential Error Evidence

The EC2 startup logs returned the following errors:

```text
botocore.exceptions.NoCredentialsError:
Unable to locate credentials
```

```text
AWS_AUTH_CREDENTIALS_PROVIDER_DELEGATE_FAILURE:
Valid credentials could not be sourced by the delegate provider
```

The logs also reported that the Systems Manager agent was unable to acquire credentials and that the account's default instance management role was not configured.

These errors confirmed that the original S3 upload failed because the EC2 instance could not obtain AWS credentials.

### Post-Correction Evidence

After associating LabInstanceProfile, the instance profile inspection returned an association with the following state:

```json
{
    "State": "associated"
}
```

The associated profile was confirmed to be LabInstanceProfile, containing LabRole.

| Verification | Before | After |
|---|---|---|
| IAM Instance Profile | None | LabInstanceProfile |
| Association Status | No association | Associated |
| Website Response | HTTP 200 OK | HTTP 200 OK |
| Expected S3 Object | Missing | Still missing |
| Configuration Correction | Required | Verified |
| End-to-End Upload | Failed | Unconfirmed |

The complete AWS resource identifiers and original command outputs were retained in the submitted technical evidence bundle.

---

## Virtualization Connection

This practical demonstrated how virtualization, networking, storage, and identity management work together within a cloud environment.

Amazon EC2 provided the virtualized compute infrastructure required to host the Apache web server. The VPC, subnets, route tables, and internet gateway provided a logically isolated virtual network.

Amazon S3 provided object storage independently of the EC2 instance's local storage. This separation allows application data to be stored independently of the lifecycle of an individual virtual machine.

The IAM instance profile provided a mechanism for the virtual machine to obtain temporary AWS credentials without requiring permanent access keys to be stored on the operating system.

CloudFormation demonstrated how an entire virtualized environment can be defined and deployed through Infrastructure as Code.

The incident also demonstrated that virtualized infrastructure can be successfully provisioned while application functionality remains incomplete due to a missing identity or security configuration.

---

## Operational Analysis

The investigation established that the problem did not originate from the website's public network connectivity.

The HTTP 200 response confirmed that the EC2 instance was reachable and that Apache was serving the website successfully.

The S3 bucket existed and had appropriate public access restrictions and encryption. However, the expected object was missing.

After inspecting the EC2 user data and startup logs, I identified the missing IAM instance profile as the underlying configuration defect.

| Property | Finding |
|---|---|
| Affected Resource | WebServer |
| Resource Type | AWS::EC2::Instance |
| Defective Property | IamInstanceProfile |
| Original Value | Null / No association |
| Required Value | LabInstanceProfile |
| Defect Classification | Security |

The missing IAM instance profile prevented the instance from obtaining the intended temporary role credentials required to authenticate its S3 request.

It was important to distinguish authentication from authorization. The original error indicated that credentials could not be located, rather than proving that an authenticated IAM identity lacked S3 permissions.

Apache could serve a local HTML file without AWS credentials, which explains why the website remained available while the storage operation failed.

### Root Cause Relationship

```mermaid
flowchart TD
    A[Missing IAM Instance Profile] --> B[Missing AWS Credentials]
    B --> C[S3 Upload Failure]
    C --> D[Expected Client Asset Missing]
    E[Apache Web Server] --> F[Local HTML File]
    F --> G[HTTP 200 OK]
```

### Operational Decisions

I avoided modifying the S3 bucket's public access settings, encryption, networking configuration, and security group because the evidence did not support those changes.

Making the bucket public would have introduced unnecessary security risks without resolving the missing credential mechanism.

Uploading the file directly from CloudShell would also have been insufficient verification because it would have used my Learner Lab session credentials rather than proving that the EC2 instance could perform the operation.

The selected correction targeted only the identified defective property.

---

## Recommendation and Correction Applied

I associated the existing LabInstanceProfile with the running EC2 instance. This instance profile contains the existing LabRole IAM role.

The association was successfully verified through the AWS CLI without terminating or replacing the instance.

For future deployments, the CloudFormation template should be corrected by adding the following property under the WebServer resource's Properties section:

```yaml
IamInstanceProfile: LabInstanceProfile
```

This change would ensure that future EC2 instances are launched with the required instance profile, provided that the profile exists in the target AWS account.

The live correction temporarily introduced configuration drift because the deployed EC2 configuration differed from the original CloudFormation template.

In a production environment, the template correction should be reviewed, tested, and committed to version control to prevent the defect from recurring.

### Additional Recommendations

- Verify that application workloads can obtain temporary IAM credentials.
- Confirm that the assigned role has the necessary S3 permissions.
- Apply least-privilege permissions to production application roles.
- Monitor application startup logs after infrastructure deployments.
- Verify backend operations in addition to website availability.
- Implement application-level checks for required storage objects.

---

## Escalation Notes

Although the missing instance profile was successfully corrected, the original startup script did not automatically rerun after the association.

An additional S3 inspection confirmed that the expected catalog object was still missing.

I attempted to identify the instance through AWS Systems Manager, but the command returned:

```json
{
    "InstanceInformationList": []
}
```

The instance was not registered as a Systems Manager managed node at the time of verification. Therefore, I could not establish a Session Manager connection to retry the original upload from within the EC2 instance.

The following items remained unconfirmed:

- Successful retrieval of temporary credentials after the correction.
- Whether LabRole had the necessary S3 write permissions.
- Successful execution of the original upload command.
- End-to-end restoration of the fleet asset service.

The configuration correction was verified, but the ticket could not be considered fully resolved at the application level.

In a production environment, I would escalate the remaining investigation to the cloud infrastructure administrator and IAM security team.

As a cloud operations intern, I would not independently modify production IAM configurations or delete production infrastructure without authorization through the appropriate change-control process.

---

## Evidence Bundle and Resource Cleanup

The technical evidence bundle was created and downloaded before deleting the deployed environment.

**Evidence Bundle:** week14-evidence-acuna-d.zip

The ZIP contained exactly four files:

- `01-stack-outputs.json`
- `02-resource-inventory.txt`
- `03-defect-evidence.txt`
- `04-verification.txt`

These files documented the original deployment, resource inventory, defective configuration, correction, and verification results.

Before deleting the CloudFormation stack, I inspected the S3 bucket and confirmed that it contained no objects. Manual object deletion was unnecessary.

The stack was deleted using:

```bash
aws cloudformation delete-stack \
  --stack-name ht-acuna-d-final \
  --region us-east-1
```

Successful deletion was verified using:

```bash
aws cloudformation wait stack-delete-complete \
  --stack-name ht-acuna-d-final \
  --region us-east-1 \
  && echo "DELETE_COMPLETE"
```

**Final Cleanup Status:** DELETE_COMPLETE

Cleanup prevented the practical environment from continuing to consume unnecessary Learner Lab resources.

---

## Lessons Learned

- A successful CloudFormation deployment does not guarantee successful application initialization.
- Client-reported symptoms should be reproduced before determining the root cause.
- Website availability does not establish that backend operations are functioning.
- EC2 instance profiles provide a secure mechanism for obtaining temporary AWS credentials.
- Authentication failures and authorization failures must be distinguished during troubleshooting.
- Startup logs provide valuable evidence when application operations fail.
- Security controls should not be weakened without evidence supporting the change.
- Infrastructure as Code templates must reflect operational corrections to prevent recurring defects.
- Verification should distinguish confirmed results from unresolved functionality.
- Evidence must be collected before and after authorized changes.
- Proper resource cleanup supports responsible cloud cost management.
- Operational limitations should be documented honestly rather than reporting results that were not observed.

---

## Professional Vocabulary

- **Infrastructure as Code (IaC):** Managing and deploying cloud infrastructure through configuration files instead of manually creating resources.

- **IAM Instance Profile:** A mechanism that associates an IAM role with an EC2 instance, allowing the instance to obtain temporary credentials for accessing AWS services.

- **Temporary Credentials:** Short-term authentication credentials that allow users or applications to access AWS resources without permanent access keys.

- **Root Cause Analysis:** The process of investigating an issue to identify its underlying cause rather than only addressing its symptoms.

- **Configuration Drift:** When the configuration of a deployed resource differs from its original infrastructure template or intended configuration.

- **Change Control:** A structured process for reviewing, approving, implementing, documenting, and verifying infrastructure changes to minimize operational risk.

- **Least Privilege:** A security principle that grants identities only the permissions necessary to perform their required tasks.

- **Post-Change Verification:** The process of collecting evidence after a modification to confirm that the intended correction was applied and existing functionality was not disrupted.

- **CloudFormation Stack Lifecycle:** The stages of managing a collection of AWS resources through CloudFormation, including creation, updates, and deletion.

- **Authentication:** The process of verifying the identity of a user, application, or resource attempting to access a system.

- **Authorization:** The process of determining which actions an authenticated identity is permitted to perform.

- **User Data:** A script or configuration supplied to an EC2 instance to perform automated initialization tasks during startup.

- **Regression Testing:** Testing existing functionality after a modification to determine whether the change introduced additional problems.

- **Logical Resource ID:** A unique identifier used to reference a resource within a CloudFormation template.

- **Physical Resource ID:** The identifier assigned by AWS to an actual deployed resource.
