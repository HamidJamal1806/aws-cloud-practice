# AWS Cloud Club Peshawar - Session 3 Labs

## Completed Labs

### 1. Account Setup
- Created AWS Free Tier account
- Enabled MFA on Root account using Google Authenticator
- Created IAM user `admin-user` with AdministratorAccess
- Downloaded and securely stored credentials

### 2. Security Configuration
- Set region to N. Virginia (us-east-1)
- Created budget alarm for $0.01
- Email alerts configured to hjamal0927@gmail.com

### 3. S3 Storage Lab
- Created S3 bucket: hamid-jamal-startup-bucket
- Successfully uploaded a test file
- Bucket region: us-east-1

### 4. Best Practices Followed
- ✅ Root account not used for daily work
- ✅ MFA enabled
- ✅ Budget alarm set (prevents unexpected charges)
- ✅ IAM user created with appropriate permissions
- ✅ Never sharing credentials

## Screenshots
- `aws-console-iam.png` - Logged in as IAM user in N. Virginia region
- `s3-bucket.png` - S3 bucket with uploaded file
- `budget-alarm.png` - $0.01 budget alert configured

## Important Notes
- Always check region (services are regional!)
- Stop EC2 instances when not in use
- NEVER commit AWS keys to GitHub
- Always use IAM user, not root
