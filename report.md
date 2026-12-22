Project Report

Project Title
EC2 Instance Launch with Enforced Tagging Policy Using AWS Tag Policies

1. Objective
To enforce mandatory tags during Amazon EC2 instance launch using custom AWS IAM policies.

2. AWS Services Used

- Amazon EC2
- AWS IAM
- AWS CloudTrail

3. Mandatory Tags

Tag Key| Tag Value
Name| Mayuri
emailID| Masked
phoneNo| Masked
Place| Pune

5. IAM Policies Created

1. EC2-Mandatory-Tag-Access
2. EC2-Mandatory-Tag-Enforcement

The access policy allows authorized EC2 operations with the required tags. The enforcement policy denies EC2 launch requests when mandatory tags are missing.

5. Implementation Steps

1. Created a dedicated IAM user.
2. Created custom IAM access and enforcement policies.
3. Attached both policies to the IAM user.
4. Logged in using the IAM user.
5. Launched an EC2 instance with all mandatory tags.
6. Tested EC2 launch without mandatory tags.
7. Verified the successful and denied launch results.

6. Testing Results

Test 1: Launch with mandatory tags

- Result: Success
- EC2 instance launched successfully.

Test 2: Launch without mandatory tags

- Result: Access Denied
- AWS denied the launch request.

7. Conclusion

Mandatory EC2 tagging was successfully enforced using custom AWS IAM policies. The testing confirmed that EC2 instances could be launched with all required tags, while requests missing mandatory tags were denied.

Author
Mayuri Santosh Bagal
