### Cloud Identity and Access Management (IAM) with AWS

* Why this topic matters as it relates to what you are studying in this module.

This is a very important topic because it is best to learn from others mistakes to not repeat them and fall into the same trap as them. 

1. **What were the three commands used for the attack?**

 * Get Credentials - The first command was to obtain security credentials to gain access to elevated role for AWS Web Application Firewall.
 * List Buckets - The second command used the credentials to list files and folders (S3 buckets). 
 * Download Files - The third command used the same credentials to download the files that was in the S3 buckets.

2. **What misconfiguration of AWS components allowed the attacker to access sensitive data?**

 The misconfiguration was that anyone with IAM role could access the S3 buckets via AWS instance. Overall the firewall was the misconfigured to allow access to the buckets. 

3. **What are two of the AWS Governance practices that could have prevented such attack?**

 One way to prevent this is to use CloudTrail, CloudWatch, and or AWS lambdia services to review and annotate specific actions taken on S3 resources. Another way to prevent this is to not allow EC2 instances to have IAM roles that allow attaching or replacing role policies in any production environment. 

## Work Cited

Anatomy of a Cloud Breach: How 100 Million Credit Card Numbers Were Exposed. (pp. 1–10). (2021). https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf
 
## Things I want to know more about
