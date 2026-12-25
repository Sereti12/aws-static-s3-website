# AWS S3 Static Website Hosting

## 1. Project Overview

This project demonstrates hands-on experience in deploying a fully functional static website using an Amazon S3 bucket. The main objective is to implement a cost-effective, highly available, serverless hosting solution while applying appropriate access control and configuration best practices.

The implementation covers bucket provisioning, controlled public access, bucket policy configuration, static web hosting, and content deployment.

---

## 2. Architecture

This solution utilizes a simple serverless architecture:

* Amazon S3 stores static files (HTML, CSS, JS)
* Public access is enabled via bucket policy
* A client (web browser) sends a request to the S3 website endpoint  
* The bucket retrieves and serves static content (HTML, CSS, JavaScript)  
* Access is controlled via a bucket policy granting public read-only access

<p align="center">
  <img src="docs/images/Architecture.jpg" alt="Architecture Diagram" width="1000"/>
</p>

***Figure 1:*** *Architecture of static website hosting using Amazon S3. This diagram demonstrates how client requests are served directly from the S3 endpoint.*

## 3. Prerequisites

Before implementing this solution, the following requirements should be met:

*	An active AWS account with access to the AWS management console. 
*	Basic familiarity with cloud concepts and object storage. 
*	Permissions that allow for the creation and configuration of bucket resources. 
*	Static website files ready for deployment (e.g., index.html, CSS, JavaScript assets).
  
## 4. Implementation

 A bucket was provisioned with the following configuration:
*	Bucket type set to General Purpose
* A globally unique bucket name is assigned. 
* Access Control Lists (ACLs) were disabled to ensure centralized access management via the bucket policies.
  
The above-mentioned configurations align with AWS best practices for simplified and secure permission control. 

<p align="center">
  <img src="docs/images/Bucket settings.png" alt="Bucket Settings Diagram" width="1000"/>
</p>

***Figure 2:*** *S3 bucket configuration with ACLs disabled. Shows the bucket setup with modern access control configurations applied.*

### 4.1 Public Access Configuration

Public access settings were adjusted to support static website hosting:
* Block Public Access is disabled. 
* Access is restricted using a bucket policy granting read-only permissions.
  
This is important as it ensures that access is enabled, while limiting exposure to only necessary actions.

<p align="center">
  <img src="docs/images/Block access.png" alt="Block access Diagram" width="1000"/>
</p>

***Figure 3:*** *Public access settings configured for static website hosting, enabling controlled public read access for content delivery.* 

### 4.2 Static Website Hosting Setup
Static website hosting was enabled on the bucket:
*	Hosting feature activated
*	Index document defined (index.html)
  
This allows the bucket to serve the web content over HTTP via the bucket website endpoint. 

<p align="center">
  <img src="docs/images/Static file.png" alt="Static file Diagram" width="1000"/>
</p>

***Figure 4:*** *Static website hosting enabled with an index document defined. This displays the configuration required for serving the web content.*

### 4.3 Bucket Policy Configuration
* A bucket policy was configured to allow public read access.
* Permission granted: s3:GetObject
* The scope is limited to only objects within the bucket.
  
This allows the users to retrieve content without exposing write or administrative permissions. 

<p align="center">
  <img src="docs/images/Policy.png" alt="Policy screenshot" width="1000"/>
</p>

***Figure 5:*** *Bucket policy granting public read access. Demonstrates controlled public access using a resource-based policy.*

#### 4.3.1 Policy Breakdown

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::myfirststaticwebsite2026/*"
    }
  ]
}
```
#### Line-by-Line Breakdown

- **Version**

Specifies the policy language version used by AWS. The value "2012-10-17" is the standard and current version for IAM policies. 

- **Statement**

Contains one or more permission rules. In this case, a single statement defines the access control behavior. 

- **Sid (Statement ID)**

A unique identifier for the policy statement. It is optional and used for readability and management. 

- **Effect**

Defines whether the rule allows or denies access.

In this policy, "Allow" grants permission to perform the specified action. 

- **Principal**

Specifies who the policy applies to.
The value "*" means the rule applies to all users (public access). 

- **Action**

Defines the operation that is permitted.
"s3:GetObject" allows users to retrieve (read/download) objects from the bucket. 

- **Resource**

Specifies the scope of the policy.
"arn:aws:s3:::myfirststaticwebsite2026/*" applies the rule to all objects within the bucket.

## 5. Deployment And Verification
* HTML, CSS, and supporting assets were uploaded to the bucket.
* Website endpoint URL retrieved from the bucket properties.
* Deployment validated by accessing the website via a browser. 

<p align="center">
  <img src="docs/images/output.png" alt="output" width="1000"/>
</p>

***Figure 6:*** *Successfully deployed a static website via bucket endpoint. Confirms the website is publicly accessible and functioning.*

## 6. Security Considerations

* Public access is enabled strictly for static content delivery.
* Bucket policy restricts access to read-only operations (s3:GetObject)
* ACLs are disabled to ensure centralized and simplified access control.
* Write and administrative actions are explicitly restricted, ensuring the bucket cannot be modified by external users.
* This setup allows public read access to all objects in the bucket.
* This is suitable for static websites but should not be used for sensitive data. 
  
## 7. Outcomes and Skills Demonstrated

This project demonstrates practical proficiency in the following:
* S3 bucket provisioning and naming conventions.
* Access control using bucket policies instead of ACLs.
* Static website hosting configuration.
* Writing and applying IAM policy JSON documents.
* Object storage and content deployment in S3.
  
## 8. Key Lessons Learned

* Public access in S3 requires both Block Public Access Settings and bucket policies to be configured correctly.
* ACLs are deprecated in favor of bucket policies for modern AWS environments.
* S3 static website endpoints support HTTP only.
* HTTPS requires additional services.
* S3 blocks public access by default
* Bucket policies control external access
* Static hosting requires both configuration and permissions
  
## 9. Future Improvements

* Enable versioning for data protection and recovery.
* Implement logging and monitoring for access visibility.
* Automate deployment through CI/CD pipelines

## 10. Conclusion

This project demonstrates the ability to design, configure, and deploy a serverless static website on AWS using Amazon S3. It highlights practical skills in cloud storage, access control, and secure content delivery aligned with industry best practices. 
