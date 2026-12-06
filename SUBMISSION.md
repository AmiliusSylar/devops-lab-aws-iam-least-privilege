# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste your 7-row table from the "become Sam" part: action, your prediction, what actually happened.

**Your answer:**

1. Open EC2 → Instances	| Allowed. | I could open the EC2 Instances page and view the instances.
2. Click Launch instances and try to launch an instance | Denied. | AWS denied the action because Sam does not have permission to launch EC2 instances.
3. Open S3 in the console and view the bucket list |Denied | The bucket list may not have been visible because Sam doesn't have permission to list all buckets.
4. Open the uploads bucket directly | Allowed. | I could open the uploads bucket after correcting the bucket permissions.
5. Upload a file and download it | Allowed. | successfully uploaded and downloaded file SamsLetterToSanta
6. Open the finance bucket directly | Denied | Sam was not allowed to access the finance bucket.
7. Open IAM → Users | Denied | IAM should deny access because the policy does not grant IAM permissions.

### Q2. Paste the full AccessDenied error Sam got when launching an instance. Which part tells you *why* the action was denied? Rewrite it in your own words.

**Your answer:**

Instance launch failed
You are not authorized to perform this operation. User: arn:aws:iam::686699774218:user/sam-intern-amilius is not authorized to perform: ec2:CreateSecurityGroup on resource: arn:aws:ec2:us-east-1:686699774218:vpc/vpc-0c191489f702038c7 because no identity-based policy allows the ec2:CreateSecurityGroup action. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/ctbjsk2kwx9md37ma1j5bu9qf for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: ctbjsk2kwx9md37ma1j5bu9qf. Encoded authorization failure message: Bs8GzTKaSGSp6m9H6VR9Fm2mYqHQc5PqaXfI0_5H5tH82kuAAmtWJhmECG0tQfw72OxONO80ot6AvtKXeI-V-YXy0EW3B02ukGFhel34uf5c0m9etKvDHK6PKEjaGEFI-1LU0RQmzBxFeWNOD4-HysaBHv4DKk3xtT53VIqMmaFs-CkWKzKYT6YloYSHvMDFjRYfOsAGmfCyb1JlkrJSoF3ghrKxuGBk6O0CGt0jM9WYN3Lt70p0tym1u-1VLZmD_uKqo9_P8STRwDtfQ1V1ph81Pf85j3KBOct-AhVT28rIeXJBsUOYClMOF4pZCIapEmiR4UkQwQeNEt7CCj-UuUyoj8FsY5kOA4totcbDWdNxwJbJVgTYM4nP8OpCeZFYvxRSpl5lbX2vVtsyGYsV-QKenTpAji0LQgpkLlSodzLcfHrYihv9B2LJfbbfDZOWE93XUDLQ99EUOCVcu0MrbxX7ylFKxiFzCdyoAxj0-aiaMAPO947WT7wnilTCZ1N0yFlGCYCkQhjf-tffd1h3vp7AsQe-sTjss7Sp80G6w8qTgKudgqIUdTZimfwoUDQtksiYxZTJmLj77EfnK30Nx_AJy85zoGSvd4um7i7M

### Q3. You found Sam's leaked key at 14:05. List, in order, the first four things you would do and explain why you deactivate before you delete.

**Your answer:**

1. Deactivate the leaked access key. This stops someone from using it to access AWS, but still letting me investigate. Deleting will remove that for me.
2. Check CloudTrail. This helped me see what actions were performed using the key.
3. Check Access Advisor and the account activity. This helps me understand which AWS services were accessed and whether anything suspicious happened.
4. Delete the access key. Once I've checked the activity, I can permanently remove the compromised key.

### Q4. **Tear down.** Paste the output of `./teardown-check.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, handle amilius
PASS  IAM user sam-intern-amilius is deleted
PASS  IAM group Clippy-Developers-amilius is deleted
PASS  customer managed policy ClippyDeveloperPolicy-amilius is deleted
PASS  no S3 bucket clippy-uploads-amilius-NNNN is left
PASS  no S3 bucket clippy-finance-amilius-NNNN is left

TEARDOWN VERIFIED (5/5) in account 686699774218
