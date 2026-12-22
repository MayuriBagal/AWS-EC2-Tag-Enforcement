EC2 Instance Launch with Enforced Tagging Policy Using AWS Tag Policies

Project Overview:
This project demonstrates mandatory tagging enforcement for Amazon EC2 instance launches using AWS IAM policies and tag-based access control.
The objective is to ensure that EC2 instances are launched with all required tags.

Mandatory Tags:
Tag Key| Tag Value
Name| Mayuri
emailID| Masked
phoneNo| Masked
Place| Pune

AWS Services Used:
- Amazon EC2
- AWS IAM
- AWS CloudTrail

IAM Policies Created:
1. EC2-Mandatory-Tag-Access
2. EC2-Mandatory-Tag-Enforcement

Implementation Steps:
1. Created a dedicated IAM user.
2. Created custom IAM policies.
3. Configured mandatory tags.
4. Attached policies to the IAM user.
5. Tested EC2 launch with all mandatory tags.
6. Tested EC2 launch without mandatory tags.
7. Verified the results using AWS.

Testing Results:
- With all mandatory tags: EC2 instance launched successfully.
- Without mandatory tags: AWS denied the launch request.

Conclusion:
Successfully implemented and tested mandatory EC2 tagging enforcement using AWS IAM policies.

Author
Mayuri Bagal
