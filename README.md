# 🔐 AWS IAM Security Project

A hands-on project demonstrating IAM best practices using Users, Groups, Policies, MFA and Access Key Management in AWS.

## Project Objectives
- Implement IAM least-privilege access
- Create IAM Users & Groups
- Apply custom identity-based policies
- Enable Multi-Factor Authentication (MFA)
- Create & test programmatic access using AWS CLI
- Rotate and revoke IAM access keys
- Validate permissions through allowed/denied AWS CLI operations

## Steps Performed
1. Created IAM Group: `developers` and attached `AmazonS3ReadOnlyAccess`
2. Created IAM User: `balaram-dev` (console + programmatic access)
3. Assigned user to `developers`
4. Enabled Virtual MFA (Authy) for user
5. Created custom policy `DevDDBPutUsers` allowing `dynamodb:PutItem` on the `Users` table
6. Attached the custom policy to the `developers` group
7. Tested allowed CLI actions and verified denied actions
8. Rotated and revoked access keys securely

## Custom policy (example)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadSpecificS3Bucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::your-bucket-name",
        "arn:aws:s3:::your-bucket-name/*"
      ]
    },
    {
      "Sid": "AllowPutOnUsersTableOnly",
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem"],
      "Resource": "arn:aws:dynamodb:ap-south-1:123456789012:table/Users"
    }
  ]
}
